# branch-previews

Preview environments for every Git branch, on your own server:

```
https://<repo>--<branch>.preview.example.com
```

Push a branch: your CI builds the images as usual, and one extra job tells your server to
pull them and start the preview. Delete the branch and the preview is removed. Your existing nginx keeps
serving your other sites, and it is **never reloaded** after the one-time setup.

A branch you name on the server, such as `main`, can also be an **environment**: a fixed hostname
(`https://my-app.example.com`), a dump of its data before every deploy, and never removed by cleanup.

No Kubernetes, no Traefik, no extra daemon: one Bash script, one small reusable workflow and
one nginx server block.

## How it works

```
your CI ── build images ───────────────────────▶ registry (e.g. ghcr.io)
   │
   └─ preview job: compose.preview.yml ── ssh ──▶ preview deploy <repo> <branch> <sha>
                                                     (pulls, never builds)

browser ──▶ nginx on the host (TLS, optional password)
              └─▶ unix socket  $PREVIEW_ROOT/<repo>--<branch>/sock/nginx.sock
                    └─▶ nginx container of the app (an extra server block)
                          └─▶ 127.0.0.1:80, the app's own nginx config
```

The trick: the host nginx has a single regex `server_name` that maps the hostname to a socket
path. Each preview's nginx container listens on its own socket. A new preview is a new socket file,
so nginx never needs to know about it.

## Requirements

- A server with Docker (Compose v2.24 or newer), nginx 1.25.1 or newer, and SSH access for a
  deploy user in the `docker` group.
- Wildcard DNS and a wildcard certificate for the preview hostnames:
  `*.example.com` for `{name}-preview.example.com`, or `*.preview.example.com` for
  `{name}.preview.example.com` (a wildcard certificate covers one level only).
- Apps on GitHub whose CI pushes their images to a registry, and a `compose.preview.yml` (see below).

## Server setup (once)

```bash
# 1. Script and example settings (no checkout needed)
URL=https://raw.githubusercontent.com/OWNER/branch-previews/v1
sudo curl -fsSL -o /usr/local/bin/preview "$URL/bin/preview" && sudo chmod 755 /usr/local/bin/preview
[ -f /etc/preview.env ] || sudo curl -fsSL -o /etc/preview.env "$URL/examples/preview.env"
sudo nano /etc/preview.env                     # set PREVIEW_HOST and the certificate paths

# 2. Directories (defaults; change them in /etc/preview.env)
sudo install -d -o deploy -g deploy -m 755 /srv/previews
sudo install -d -o deploy -g deploy -m 700 /srv/preview-config
sudo install -d -o deploy -g deploy -m 700 /srv/preview-backups   # only for environments

# 3. Only for private images: let the deploy user pull them
#    (for GHCR: a classic token with only read:packages, from github.com/settings/tokens)
sudo -u deploy docker login ghcr.io -u <github-user>

# 4. nginx: the only reload you need (again only when a new version changes this config)
preview nginx-config | sudo tee /etc/nginx/sites-enabled/preview.conf
sudo nginx -t && sudo systemctl reload nginx

# 5. Optional: remove previews that were not deployed for 14 days (environments are kept)
echo '0 4 * * * deploy /usr/local/bin/preview prune 14' | sudo tee /etc/cron.d/preview-prune
```

To update later, run the first `curl` line again (with a newer tag if you like). If you start using
environments, set `PREVIEW_ENV_HOST` in `/etc/preview.env` and run step 4 again.

Check two things:

- nginx (`www-data`) must be able to enter `$PREVIEW_ROOT`, including its parent directories.
- In nginx, **a wildcard `server_name` (`*.example.com`) always wins over a regex**. If you have
  one that covers the preview or environment hostnames, they will never reach the new blocks. Check with
  `grep -rn 'server_name.*\*\.' /etc/nginx/`.

## SSH key for GitHub

Create a separate key that can only run `deploy` and `remove`:

```bash
ssh-keygen -t ed25519 -f preview_key -N '' -C branch-previews
```

Add the public key to `~deploy/.ssh/authorized_keys` on the server:

```
restrict,command="/usr/local/bin/preview ssh" ssh-ed25519 AAAA... branch-previews
```

Anyone in the `docker` group is effectively root, so this restriction matters. Other keys
of the deploy user are not affected.

## App setup

1. **Build and push images in your CI**, tagged with the commit SHA, for example
   `ghcr.io/owner/my-app-php:<sha>`. How you build is up to you; branch-previews only pulls.
2. **Add a preview job** that runs after the build. See [`examples/ci.yml`](examples/ci.yml):

   ```yaml
   preview:
     needs: build
     if: ${{ !failure() && !cancelled() }}     # also runs on branch delete
     uses: OWNER/branch-previews/.github/workflows/preview.yml@v1
     permissions:
       contents: read
       statuses: write     # the 'preview' link on the pull request
     with:
       ssh_host: ${{ vars.PREVIEW_SSH_HOST }}
       ssh_known_hosts: ${{ vars.PREVIEW_SSH_KNOWN_HOSTS }}
     secrets:
       ssh_key: ${{ secrets.PREVIEW_SSH_KEY }}
   ```

   Make sure your workflow also runs `on: delete`, so a deleted branch removes its preview.
   **Previews only for pull requests** (fewer CI minutes): trigger on `push` to `main` and on
   `pull_request` (`opened`, `synchronize`, `reopened`, `closed`) instead of every push and `delete`.
   The workflow then deploys the pull request's head branch at its head commit (not GitHub's merge
   commit, so build the images for `github.event.pull_request.head.sha`), and closing the pull
   request removes the preview. A pull request from a fork gets no secrets and is skipped. GitHub runs no
   `pull_request` workflows while a pull request has a merge conflict, so its preview is not updated until the conflict
   is resolved, and one closed in that state is left for `prune`.
   With `permissions: statuses: write` on this job, every commit gets a `preview` status whose
   *Details* link opens the preview, right next to the checks of its pull request.
   You don't need to fork this repository. `@v1` follows the latest v1 release; to control
   updates yourself, pin a commit SHA instead (the workflow receives your SSH key).
   Prefer no external workflow at all? [`examples/ci-inline.yml`](examples/ci-inline.yml) has
   the same steps inline.
3. **Set the repository (or organization) variables and secret:**

   ```bash
   gh variable set PREVIEW_SSH_HOST        -R owner/app --body 'deploy@example.com'
   gh variable set PREVIEW_SSH_KNOWN_HOSTS -R owner/app --body "$(ssh-keyscan -t ed25519 example.com 2>/dev/null)"
   gh secret   set PREVIEW_SSH_KEY         -R owner/app < preview_key
   ```

4. **Add a `compose.preview.yml`** to the root of the repository, see
   [`examples/compose.preview.yml`](examples/compose.preview.yml). It is always taken from the deployed commit (for a pull request: its head commit).
   - Refer to your images with `${PREVIEW_SHA}`, e.g. `image: ghcr.io/owner/my-app-php:${PREVIEW_SHA}`.
     Nothing is built on the server; a `build:` section is ignored.
   - It needs a service `nginx`, based on the official nginx image (which includes `conf.d/*.conf`),
     listening on port 80. Both can be changed with `PREVIEW_WEB_SERVICE` and `PREVIEW_WEB_PORT`.
   - Only this file is sent to the server. Code, dependencies and configuration belong **in the images**,
     so don't bind-mount source code.
   - No `container_name:`, otherwise two branches clash. Published ports are fine; they are removed.

## Configuration, secrets and passwords per app

Put them on the server in `$PREVIEW_CONFIG_DIR/<repo>/` (default `/srv/preview-config/<repo>/`).
`<repo>` is the cleaned-up name: lowercase letters, digits and dashes, so `My_App` becomes `my-app`.
All branches of a repo share this directory.

- **`.env`**: its variables can be used in `compose.preview.yml`, like `${DB_PASSWORD}`.
  Use `env_file: ${PREVIEW_CONFIG}/.env` to pass them to a container as well.
- **`htpasswd`**: if present, all previews of this repo ask for a password. Without it they are public.
  Create one with:

  ```bash
  printf 'reviewer:%s\n' "$(openssl passwd -apr1)" > /srv/preview-config/my-app/htpasswd
  ```

  A change takes effect on the next deploy of each branch.
- **Other files** (keys, certificates): mount them with `${PREVIEW_CONFIG}/...`.

These variables are always available in `compose.preview.yml`:

| variable | example |
|---|---|
| `PREVIEW_SHA` | the deployed commit, e.g. `3f2a9c1...` |
| `PREVIEW_CONFIG` | `/srv/preview-config/my-app` |
| `PREVIEW_URL` | `https://my-app--feature-x.preview.example.com` |
| `PREVIEW_NAME` | `my-app--feature-x` |
| `PREVIEW_REPO`, `PREVIEW_BRANCH` | `My_App`, `feature/x` |

## Environments

Previews come and go; an environment stays. Name its branch, and the label that becomes its
hostname, in `$PREVIEW_CONFIG_DIR/<repo>/environments`, one per line:

```
# <branch> <label>
main     my-app
release  my-app-acc
```

With `PREVIEW_ENV_HOST={name}.example.com`, `main` is served at `https://my-app.example.com`, and
still at its preview hostname too. Labels are lowercase letters, digits and single dashes. An
environment differs from a preview in three ways:

- **Never removed by accident.** `prune`, `remove <repo>`, `remove --all` and a deleted branch keep
  it; only `preview remove <repo> <branch>` on the server removes it, data included. Take a branch out
  of the file and it is a plain preview again from its next deploy.
- **Dumped before every deploy**, after the new images are pulled and while the old version still
  runs, if `$PREVIEW_CONFIG_DIR/<repo>/dump` exists. That file holds one line of `docker compose`
  arguments whose output is the dump (split on spaces, no quoting), for example:

  ```
  exec -T db pg_dump -U app -Fc app
  ```

  Dumps go to `$PREVIEW_BACKUP_ROOT/<repo>--<branch>/`; the newest `PREVIEW_KEEP_DUMPS` are kept,
  counting the ones made by hand or from cron (`preview dump <repo> <branch>`), so keep enough for
  your cron interval. If the dump fails or is empty, the deploy stops and the old version keeps
  running; to deploy anyway, move the `dump` file aside for one deploy. If nothing is running,
  the deploy goes ahead without a dump. Copy dumps off the server if the data matters.
- **`PREVIEW_URL`** is the environment's own hostname.

How it works: `deploy` makes a symlink `$PREVIEW_ROOT/<label>` to the instance, and `nginx-config`
adds `PREVIEW_ENV_HOST` as a second `server_name` to the same server block, so nginx follows it. Still
no reload per environment. A label never contains `--` and a preview name always does, so the two
never take each other's hostnames. One certificate must cover both patterns: with
`{name}.preview.example.com` and `{name}.example.com`, request it for `*.preview.example.com` and
`*.example.com` together. Every hostname of the `PREVIEW_ENV_HOST` shape that no other server block
names exactly reaches this block, and gets a 502 if no environment has that label.

## Server settings

All settings live in `/etc/preview.env` (another location: set `PREVIEW_ENV`):

| setting | default | |
|---|---|---|
| `PREVIEW_HOST` | (required) | hostname pattern; `{name}` becomes `<repo>--<branch>` |
| `PREVIEW_SSL_CERT`, `PREVIEW_SSL_KEY` | | wildcard certificate, used by `nginx-config` |
| `PREVIEW_ROOT` | `/srv/previews` | one directory per preview |
| `PREVIEW_CONFIG_DIR` | `/srv/preview-config` | per repo: `.env`, `htpasswd`, files |
| `PREVIEW_WEB_SERVICE` | `nginx` | compose service that serves HTTP |
| `PREVIEW_WEB_PORT` | `80` | port that service listens on |
| `PREVIEW_HELPER_IMAGE` | `alpine` | used to delete root-owned files |
| `PREVIEW_ENV_HOST` | (none) | hostname pattern for environments, e.g. `{name}.example.com` |
| `PREVIEW_BACKUP_ROOT` | `/srv/preview-backups` | dumps of environments, one directory each |
| `PREVIEW_KEEP_DUMPS` | `14` | dumps kept per environment |

Examples of `PREVIEW_HOST`: `{name}.preview.example.com`, `{name}-preview.example.com`,
`pr-{name}.example.com`. Run `preview nginx-config` again after changing it, `PREVIEW_ENV_HOST`,
`PREVIEW_ROOT` or a certificate.

## Usage on the server

```bash
preview list                         # all previews and environments (* = password protected)
preview logs my-app feature/x        # recent logs
preview dump my-app main             # dump an environment now
preview remove my-app feature/x      # one preview, or one environment
preview remove my-app                # all previews of a repo (environments are kept)
preview remove --all                 # all previews (environments are kept)
preview prune 7                      # previews not deployed for 7 days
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

## License

MIT
