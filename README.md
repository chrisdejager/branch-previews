# compose-deploy

Deploy Git branches of your Docker Compose apps to your own server, behind the nginx that already
serves your other sites:

```
https://<repo>--<branch>.preview.example.com     every branch or pull request (a preview)
https://my-app.example.com                       main, an environment of my-app
```

Your CI builds the images as usual; one extra job tells the server to pull and start them. A
deleted branch or closed pull request removes its preview. An environment keeps its hostname, is
dumped before every deploy and is never removed by cleanup. nginx is **never reloaded** after
the one-time setup.

No Kubernetes, no Traefik, no extra daemon: one Bash script, one small reusable workflow and one
nginx server block. Reference: [docs/reference.md](docs/reference.md).

## How it works

```
your CI ── build images ───────────────────────▶ registry (e.g. ghcr.io)
   └─ deploy job: compose.deploy.yml ── ssh ──▶ compose-deploy deploy <repo> <branch> <sha>
                                                     (pulls, never builds)

browser ──▶ host nginx (TLS, optional password)
              └─▶ unix socket $DEPLOY_ROOT/<repo>--<branch>/sock/nginx.sock
                    └─▶ the app's nginx container
```

The host nginx has one regex `server_name` that maps the hostname to a socket path. A new
instance is a new socket file, so nginx never needs to know about it.

## Requirements

- Docker with Compose v2.24+, nginx 1.25.1+, and a deploy user in the `docker` group.
- Wildcard DNS and a wildcard certificate for the preview hostnames (`*.preview.example.com` for
  `{name}.preview.example.com`; a wildcard covers one level only).
- Apps whose CI pushes images to a registry.

## Server setup (once)

```bash
# 1. Script and settings
URL=https://raw.githubusercontent.com/OWNER/compose-deploy/v2
sudo curl -fsSL -o /usr/local/bin/compose-deploy "$URL/bin/compose-deploy" && sudo chmod 755 /usr/local/bin/compose-deploy
[ -f /etc/compose-deploy.env ] || sudo curl -fsSL -o /etc/compose-deploy.env "$URL/examples/compose-deploy.env"
sudo nano /etc/compose-deploy.env              # DEPLOY_PREVIEW_HOST and the certificate paths

# 2. Directories (defaults; see docs/reference.md#server-settings)
sudo install -d -o deploy -g deploy -m 755 /srv/deploys
sudo install -d -o deploy -g deploy -m 700 /srv/deploy-config /srv/deploy-backups

# 3. Private images only (GHCR: a classic token with read:packages)
sudo -u deploy docker login ghcr.io -u <github-user>

# 4. nginx: the only reload (again only when a new version changes this config)
compose-deploy nginx-config | sudo tee /etc/nginx/sites-enabled/compose-deploy.conf
sudo nginx -t && sudo systemctl reload nginx

# 5. Optional: remove previews not deployed for 14 days (environments are kept)
echo '0 4 * * * deploy /usr/local/bin/compose-deploy prune 14' | sudo tee /etc/cron.d/compose-deploy-prune
```

To update, run the first `curl` line again. Check two things:

- nginx (`www-data`) can enter `$DEPLOY_ROOT` and its parent directories.
- **A wildcard `server_name` (`*.example.com`) always wins over a regex.** If one covers your
  preview or environment hostnames, they never reach this block: `grep -rn 'server_name.*\*\.' /etc/nginx/`.

**SSH key for CI**, allowed to run only `deploy` and `remove` (the `docker` group is effectively root):

```bash
ssh-keygen -t ed25519 -f deploy_key -N '' -C compose-deploy
```

Add the public key to `~deploy/.ssh/authorized_keys`:

```
restrict,command="/usr/local/bin/compose-deploy ssh" ssh-ed25519 AAAA... compose-deploy
```

## App setup

1. **Build and push images in CI**, tagged with the commit SHA (`ghcr.io/owner/my-app-php:<sha>`).
2. **Add a deploy job** after the build ([`examples/ci.yml`](examples/ci.yml); without an external
   workflow: [`examples/ci-inline.yml`](examples/ci-inline.yml)):

   ```yaml
   deploy:
     needs: build
     if: ${{ !failure() && !cancelled() }}     # also runs when the build is skipped
     uses: OWNER/compose-deploy/.github/workflows/deploy.yml@v2   # or pin a commit SHA
     permissions:
       contents: read
       statuses: write     # a 'deploy' status with the URL on the commit
     with:
       ssh_host: ${{ vars.DEPLOY_SSH_HOST }}
       ssh_known_hosts: ${{ vars.DEPLOY_SSH_KNOWN_HOSTS }}
     secrets:
       ssh_key: ${{ secrets.DEPLOY_SSH_KEY }}
   ```

   Trigger it either on every `push` plus `delete`, or (fewer CI minutes) on `push` to `main` plus
   `pull_request` (`opened`, `synchronize`, `reopened`, `closed`). See
   [triggers](docs/reference.md#triggers) for the details of pull requests.
3. **Set the variables and secret:**

   ```bash
   gh variable set DEPLOY_SSH_HOST        -R owner/app --body 'deploy@example.com'
   gh variable set DEPLOY_SSH_KNOWN_HOSTS -R owner/app --body "$(ssh-keyscan -t ed25519 example.com 2>/dev/null)"
   gh secret   set DEPLOY_SSH_KEY         -R owner/app < deploy_key
   ```

4. **Add `compose.deploy.yml`** to the repository root ([example](examples/compose.deploy.yml)).
   It is the only file the server gets, taken from the deployed commit.
   - Images by `${DEPLOY_SHA}`; nothing is built on the server.
   - A service `nginx` (official image, which includes `conf.d/*.conf`) on port 80; both can be changed.
   - No bind mounts of source code, no `container_name:`. Published ports are removed.
   - Optional: a [`dump` service](docs/reference.md#dumps).

Secrets, a password (`htpasswd`) and which branches are environments go on the server, per repo:
see [configuration per app](docs/reference.md#configuration-per-app) and
[environments](docs/reference.md#environments).

## Usage on the server

```bash
compose-deploy list                         # all instances (* = password protected)
compose-deploy logs my-app feature/x        # recent logs
compose-deploy dump my-app main             # dump now
compose-deploy remove my-app feature/x      # one preview, or one environment
compose-deploy remove my-app                # all previews of a repo (environments are kept)
compose-deploy remove --all                 # all previews (environments are kept)
compose-deploy prune 7                      # previews not deployed for 7 days
```

## License

MIT
