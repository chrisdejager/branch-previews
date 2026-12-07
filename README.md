# compose-deploy

Deploy every Git branch of your Docker Compose apps to your own server. Every branch gets a
preview, and the branches you name, such as `main`, are environments:

```
https://<repo>--<branch>.preview.example.com     every branch (a preview)
https://my-app.example.com                       main, an environment of my-app
```

Push a branch: your CI builds the images as usual, and one extra job tells your server to
pull them and start them. Delete the branch and its preview is removed. An environment has a fixed hostname,
gets a dump of its data before every deploy, and is never removed by cleanup. Your existing nginx keeps
serving your other sites, and it is **never reloaded** after the one-time setup.

No Kubernetes, no Traefik, no extra daemon: one Bash script, one small reusable workflow and
one nginx server block.

## How it works

```
your CI ── build images ───────────────────────▶ registry (e.g. ghcr.io)
   │
   └─ deploy job: compose.deploy.yml ── ssh ──▶ compose-deploy deploy <repo> <branch> <sha>
                                                     (pulls, never builds)

browser ──▶ nginx on the host (TLS, optional password)
              └─▶ unix socket  $DEPLOY_ROOT/<repo>--<branch>/sock/nginx.sock
                    └─▶ nginx container of the app (an extra server block)
                          └─▶ 127.0.0.1:80, the app's own nginx config
```

The trick: the host nginx has a single regex `server_name` that maps the hostname to a socket
path. Each instance's nginx container listens on its own socket. A new instance is a new socket file,
so nginx never needs to know about it.

## Requirements

- A server with Docker (Compose v2.24 or newer), nginx 1.25.1 or newer, and SSH access for a
  deploy user in the `docker` group.
- Wildcard DNS and a wildcard certificate for the preview hostnames:
  `*.example.com` for `{name}-preview.example.com`, or `*.preview.example.com` for
  `{name}.preview.example.com` (a wildcard certificate covers one level only).
- Apps on GitHub whose CI pushes their images to a registry, and a `compose.deploy.yml` (see below).

## Server setup (once)

```bash
# 1. Script and example settings (no checkout needed)
URL=https://raw.githubusercontent.com/OWNER/compose-deploy/v2
sudo curl -fsSL -o /usr/local/bin/compose-deploy "$URL/bin/compose-deploy" && sudo chmod 755 /usr/local/bin/compose-deploy
[ -f /etc/compose-deploy.env ] || sudo curl -fsSL -o /etc/compose-deploy.env "$URL/examples/compose-deploy.env"
sudo nano /etc/compose-deploy.env              # set DEPLOY_PREVIEW_HOST and the certificate paths

# 2. Directories (defaults; change them in /etc/compose-deploy.env)
sudo install -d -o deploy -g deploy -m 755 /srv/deploys
sudo install -d -o deploy -g deploy -m 700 /srv/deploy-config
sudo install -d -o deploy -g deploy -m 700 /srv/deploy-backups   # only for environments

# 3. Only for private images: let the deploy user pull them
#    (for GHCR: a classic token with only read:packages, from github.com/settings/tokens)
sudo -u deploy docker login ghcr.io -u <github-user>

# 4. nginx: the only reload you need (again only when a new version changes this config)
compose-deploy nginx-config | sudo tee /etc/nginx/sites-enabled/compose-deploy.conf
sudo nginx -t && sudo systemctl reload nginx

# 5. Optional: remove previews that were not deployed for 14 days (environments are kept)
echo '0 4 * * * deploy /usr/local/bin/compose-deploy prune 14' | sudo tee /etc/cron.d/compose-deploy-prune
```

To update later, run the first `curl` line again (with a newer tag if you like). If you start using
environments, set `DEPLOY_ENV_HOST` in `/etc/compose-deploy.env` and run step 4 again.

Check two things:

- nginx (`www-data`) must be able to enter `$DEPLOY_ROOT`, including its parent directories.
- In nginx, **a wildcard `server_name` (`*.example.com`) always wins over a regex**. If you have
  one that covers the preview or environment hostnames, they will never reach the new blocks. Check with
  `grep -rn 'server_name.*\*\.' /etc/nginx/`.

## SSH key for GitHub

Create a separate key that can only run `deploy` and `remove`:

```bash
ssh-keygen -t ed25519 -f deploy_key -N '' -C compose-deploy
```

Add the public key to `~deploy/.ssh/authorized_keys` on the server:

```
restrict,command="/usr/local/bin/compose-deploy ssh" ssh-ed25519 AAAA... compose-deploy
```

Anyone in the `docker` group is effectively root, so this restriction matters. Other keys
of the deploy user are not affected.

## App setup

1. **Build and push images in your CI**, tagged with the commit SHA, for example
   `ghcr.io/owner/my-app-php:<sha>`. How you build is up to you; compose-deploy only pulls.
2. **Add a deploy job** that runs after the build. See [`examples/ci.yml`](examples/ci.yml):

   ```yaml
   deploy:
     needs: build
     if: ${{ !failure() && !cancelled() }}     # also runs on branch delete
     uses: OWNER/compose-deploy/.github/workflows/deploy.yml@v2
     permissions:
       contents: read
       statuses: write     # the 'deploy' link on the pull request
     with:
       ssh_host: ${{ vars.DEPLOY_SSH_HOST }}
       ssh_known_hosts: ${{ vars.DEPLOY_SSH_KNOWN_HOSTS }}
     secrets:
       ssh_key: ${{ secrets.DEPLOY_SSH_KEY }}
   ```

   Make sure your workflow also runs `on: delete`, so a deleted branch removes its preview.
   **Previews only for pull requests** (fewer CI minutes): trigger on `push` to `main` and on
   `pull_request` (`opened`, `synchronize`, `reopened`, `closed`) instead of every push and `delete`.
   The workflow then deploys the pull request's head branch at its head commit (not GitHub's merge
   commit, so build the images for `github.event.pull_request.head.sha`), and closing the pull
   request removes the preview. A pull request from a fork gets no secrets and is skipped. GitHub runs no
   `pull_request` workflows while a pull request has a merge conflict, so its preview is not updated until the conflict
   is resolved, and one closed in that state is left for `prune`.
   With `permissions: statuses: write` on this job, every commit gets a `deploy` status whose
   *Details* link opens the deployed site, right next to the checks of its pull request.
   You don't need to fork this repository. `@v2` follows the latest v2 release; to control
   updates yourself, pin a commit SHA instead (the workflow receives your SSH key).
   Prefer no external workflow at all? [`examples/ci-inline.yml`](examples/ci-inline.yml) has
   the same steps inline.
3. **Set the repository (or organization) variables and secret:**

   ```bash
   gh variable set DEPLOY_SSH_HOST        -R owner/app --body 'deploy@example.com'
   gh variable set DEPLOY_SSH_KNOWN_HOSTS -R owner/app --body "$(ssh-keyscan -t ed25519 example.com 2>/dev/null)"
   gh secret   set DEPLOY_SSH_KEY         -R owner/app < deploy_key
   ```

4. **Add a `compose.deploy.yml`** to the root of the repository, see
   [`examples/compose.deploy.yml`](examples/compose.deploy.yml). It is always taken from the deployed commit (for a pull request: its head commit).
   - Refer to your images with `${DEPLOY_SHA}`, e.g. `image: ghcr.io/owner/my-app-php:${DEPLOY_SHA}`.
     Nothing is built on the server; a `build:` section is ignored.
   - It needs a service `nginx`, based on the official nginx image (which includes `conf.d/*.conf`),
     listening on port 80. Both can be changed with `DEPLOY_WEB_SERVICE` and `DEPLOY_WEB_PORT`.
   - Only this file is sent to the server. Code, dependencies and configuration belong **in the images**,
     so don't bind-mount source code.
   - No `container_name:`, otherwise two branches clash. Published ports are fine; they are removed.
   - Optional: a `dump` service that dumps the data, see [Dumps](#dumps).

## Configuration, secrets and passwords per app

Put them on the server in `$DEPLOY_CONFIG_DIR/<repo>/` (default `/srv/deploy-config/<repo>/`).
`<repo>` is the cleaned-up name: lowercase letters, digits and dashes, so `My_App` becomes `my-app`.
All branches of a repo share this directory.

- **`.env`**: its variables can be used in `compose.deploy.yml`, like `${DB_PASSWORD}`.
  Use `env_file: ${DEPLOY_CONFIG}/.env` to pass them to a container as well.
- **`htpasswd`**: if present, all previews and environments of this repo ask for a password.
  Without it they are public. Create one with:

  ```bash
  printf 'reviewer:%s\n' "$(openssl passwd -apr1)" > /srv/deploy-config/my-app/htpasswd
  ```

  A change takes effect on the next deploy of each branch.
- **`environments`**: which branches are environments, see below.
- **Other files** (keys, certificates): mount them with `${DEPLOY_CONFIG}/...`.

These variables are always available in `compose.deploy.yml`:

| variable | example |
|---|---|
| `DEPLOY_SHA` | the deployed commit, e.g. `3f2a9c1...` |
| `DEPLOY_CONFIG` | `/srv/deploy-config/my-app` |
| `DEPLOY_URL` | `https://my-app--feature-x.preview.example.com`, or an environment's own hostname |
| `DEPLOY_NAME` | `my-app--feature-x` |
| `DEPLOY_REPO`, `DEPLOY_BRANCH` | `My_App`, `feature/x` |

## Environments

Previews come and go; an environment stays. Name its branch, and the label that becomes its
hostname, in `$DEPLOY_CONFIG_DIR/<repo>/environments`, one per line:

```
# <branch> <label>
main     my-app
release  my-app-acc
```

With `DEPLOY_ENV_HOST={name}.example.com`, `main` is served at `https://my-app.example.com`, and
still at its preview hostname too. Labels are lowercase letters, digits and single dashes. An
environment differs from a preview in three ways:

- **Never removed by accident.** `prune`, `remove <repo>`, `remove --all` and a deleted branch keep
  it; only `compose-deploy remove <repo> <branch>` on the server removes it, data included. Take a branch out
  of the file and it is a plain preview again from its next deploy.
- **Dumped before every deploy**, if its compose file has a `dump` service (see [Dumps](#dumps)).
- **`DEPLOY_URL`** is the environment's own hostname.

How it works: `deploy` makes a symlink `$DEPLOY_ROOT/<label>` to the instance, and `nginx-config`
adds `DEPLOY_ENV_HOST` as a second `server_name` to the same server block, so nginx follows it. Still
no reload per environment. A label never contains `--` and a preview name always does, so the two
never take each other's hostnames. One certificate must cover both patterns: with
`{name}.preview.example.com` and `{name}.example.com`, request it for `*.preview.example.com` and
`*.example.com` together. Every hostname of the `DEPLOY_ENV_HOST` shape that no other server block
names exactly reaches this block, and gets a 502 if no environment has that label.

## Dumps

How to dump an app's data belongs to the app, so it lives in its `compose.deploy.yml`: a service
named `dump`, in a profile `dump` so that `up` doesn't start it. Whatever it writes to stdout
is the dump. For PostgreSQL:

```yaml
  dump:
    image: postgres:17
    profiles: [dump]
    environment:
      PGPASSWORD: ${DB_PASSWORD}
    command: pg_dump -h db -U app -Fc app
```

Any database or files work the same way, for example `mysqldump -h db ...`, or
`tar -C /data -cf - .` with the uploads volume mounted at `/data:ro`. It runs with
`docker compose run --rm -T --no-deps dump`, in the app's network, next to the running containers.

- **When:** before every deploy of an environment, after the new images are pulled and while the
  old version still runs, with the compose file of the running version. And whenever you run
  `compose-deploy dump <repo> <branch>`, by hand or from cron, for a preview too.
- **Where:** `$DEPLOY_BACKUP_ROOT/<repo>--<branch>/<UTC time>-<sha>.dump`. The newest
  `DEPLOY_KEEP_DUMPS` are kept, counting the ones made by hand or from cron, so keep enough for your
  cron interval. Copy dumps off the server if the data matters.
- **When it fails:** if the dump fails or is empty, the deploy stops and the old version keeps
  running. Without a `dump` service, or if nothing is running, the deploy goes ahead without a
  dump. So to deploy anyway, stop the environment (`docker compose -p my-app--main stop`) and run
  the deploy job again.

## Server settings

All settings live in `/etc/compose-deploy.env` (another location: set `DEPLOY_SETTINGS`):

| setting | default | |
|---|---|---|
| `DEPLOY_PREVIEW_HOST` | (required) | hostname pattern; `{name}` becomes `<repo>--<branch>` |
| `DEPLOY_SSL_CERT`, `DEPLOY_SSL_KEY` | | wildcard certificate, used by `nginx-config` |
| `DEPLOY_ROOT` | `/srv/deploys` | one directory per instance |
| `DEPLOY_CONFIG_DIR` | `/srv/deploy-config` | per repo: `.env`, `htpasswd`, `environments`, files |
| `DEPLOY_WEB_SERVICE` | `nginx` | compose service that serves HTTP |
| `DEPLOY_WEB_PORT` | `80` | port that service listens on |
| `DEPLOY_HELPER_IMAGE` | `alpine` | used to delete root-owned files |
| `DEPLOY_ENV_HOST` | (none) | hostname pattern for environments, e.g. `{name}.example.com` |
| `DEPLOY_BACKUP_ROOT` | `/srv/deploy-backups` | dumps, one directory per instance |
| `DEPLOY_KEEP_DUMPS` | `14` | dumps kept per instance |

Examples of `DEPLOY_PREVIEW_HOST`: `{name}.preview.example.com`, `{name}-preview.example.com`,
`pr-{name}.example.com`. Run `compose-deploy nginx-config` again after changing it, `DEPLOY_ENV_HOST`,
`DEPLOY_ROOT` or a certificate.

## Usage on the server

```bash
compose-deploy list                         # all previews and environments (* = password protected)
compose-deploy logs my-app feature/x        # recent logs
compose-deploy dump my-app main             # dump now
compose-deploy remove my-app feature/x      # one preview, or one environment
compose-deploy remove my-app                # all previews of a repo (environments are kept)
compose-deploy remove --all                 # all previews (environments are kept)
compose-deploy prune 7                      # previews not deployed for 7 days
```

## Good to know

- **Names:** repo and branch become lowercase with dashes: `My_App` and `feature/Login` give
  `my-app--feature-login`. Names that would exceed the DNS limit of 63 characters are
  shortened and get a short hash.
- **Pull before stop:** new images are pulled first. If that fails, the previous version keeps running.
- **Data survives redeploys:** volumes are kept on a redeploy and removed only by `remove` or `prune`
  (environments: only by `remove <repo> <branch>`).
- **Images:** old images are removed from the server on redeploy and remove. They stay in your
  registry; on GHCR, clean them up under your packages (private packages count towards your storage).
- **Real client IP:** the app sees `127.0.0.1` as proxy and gets `X-Forwarded-For`, `-Proto` and `-Host`.
  Trust `127.0.0.1` as a proxy in your framework, or it may generate `http://` links.
- **IPv6:** the generated config listens on `[::]` too. Remove those lines if your server has no IPv6.
- **Stale socket:** a socket left behind by a hard crash prevents nginx from starting in that
  container. Every deploy removes it, so pushing again fixes it.

## Upgrading from branch-previews (v1)

v2 renames everything from `preview` to `compose-deploy`, and the dump moves from a `dump` file
on the server to a `dump` service in the app's compose file. Running instances, their volumes
and their data stay; instance names (`<repo>--<branch>`) don't change. Do the server first; app
deploys fail between the two steps.

1. **Server:** install the script as in step 1 of the setup, then carry over your settings:

   ```bash
   sed 's/PREVIEW_/DEPLOY_/g; s/DEPLOY_HOST/DEPLOY_PREVIEW_HOST/g' /etc/preview.env \
     | sudo tee /etc/compose-deploy.env
   ```

   Keep your directories: if you used the defaults, add `DEPLOY_ROOT=/srv/previews`,
   `DEPLOY_CONFIG_DIR=/srv/preview-config` and `DEPLOY_BACKUP_ROOT=/srv/preview-backups` to
   `/etc/compose-deploy.env`. Rename the compose file of every running instance, so that `list`,
   `logs` and the next deploy still find it:

   ```bash
   for f in /srv/previews/*--*/src/compose.preview.yml; do
     sed 's/PREVIEW_/DEPLOY_/g' "$f" > "${f%/*}/compose.deploy.yml" && rm "$f"
   done
   ```

   Then replace the nginx config (one reload), and update the SSH key and the cron job:

   ```bash
   sudo rm /etc/nginx/sites-enabled/preview.conf
   compose-deploy nginx-config | sudo tee /etc/nginx/sites-enabled/compose-deploy.conf
   sudo nginx -t && sudo systemctl reload nginx
   sudo sed -i 's#/usr/local/bin/preview ssh#/usr/local/bin/compose-deploy ssh#' ~deploy/.ssh/authorized_keys
   sudo sed -i 's#/usr/local/bin/preview #/usr/local/bin/compose-deploy #' /etc/cron.d/preview-prune
   sudo rm /usr/local/bin/preview /etc/preview.env
   ```

   A repo's `dump` file is no longer used: delete it after step 2.
2. **Each app:** rename `compose.preview.yml` to `compose.deploy.yml`, replace `PREVIEW_` with
   `DEPLOY_` in it, add a `dump` service if the old `dump` file had a command, and call
   `OWNER/compose-deploy/.github/workflows/deploy.yml@v2`. The variables and secret may keep their
   old names (`PREVIEW_SSH_*`) as long as the caller passes them. The commit status is now
   called `deploy` instead of `preview`.

## License

MIT
