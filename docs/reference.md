# compose-deploy reference

Setup is in the [README](../README.md); this page has the details.

## Triggers

- **Every branch:** `on: push` and `on: delete`. A deleted branch removes its preview.
- **Pull requests only:** `on: push` to `main` and `on: pull_request` (`opened`, `synchronize`,
  `reopened`, `closed`). The workflow deploys the head branch at its head commit, not GitHub's
  merge commit, so build the images for `github.event.pull_request.head.sha`. Closing the pull
  request removes the preview.
- A pull request from a fork gets no secrets and is skipped.
- GitHub runs no `pull_request` workflows while a pull request has a merge conflict: its preview
  is not updated until the conflict is resolved, and one closed in that state is left for `prune`.
- With `statuses: write`, every deployed commit gets a `deploy` status whose *Details* link opens
  the site, next to the checks of its pull request.
- `@v2` follows the latest v2 release. The workflow receives your SSH key, so pin a commit SHA if
  you want to control updates yourself.

## Configuration per app

Per repo on the server, in `$DEPLOY_CONFIG_DIR/<repo>/` (default `/srv/deploy-config/<repo>/`).
`<repo>` is cleaned up to lowercase letters, digits and dashes (`My_App` → `my-app`). All
branches of a repo share it.

- **`.env`**: variables for `compose.deploy.yml`, like `${DB_PASSWORD}`. Pass them to a container
  with `env_file: ${DEPLOY_CONFIG}/.env`.
- **`htpasswd`**: if present, every preview and environment of the repo asks for a password;
  without it they are public. Takes effect on the next deploy of each branch.

  ```bash
  printf 'reviewer:%s\n' "$(openssl passwd -apr1)" > /srv/deploy-config/my-app/htpasswd
  ```

- **`environments`**: which branches are environments, see below.
- **Other files** (keys, certificates): mount them with `${DEPLOY_CONFIG}/...`.

Always available in `compose.deploy.yml`:

| variable | example |
|---|---|
| `DEPLOY_SHA` | the deployed commit |
| `DEPLOY_CONFIG` | `/srv/deploy-config/my-app` |
| `DEPLOY_URL` | `https://my-app--feature-x.preview.example.com`, or the environment's hostname |
| `DEPLOY_NAME` | `my-app--feature-x` |
| `DEPLOY_REPO`, `DEPLOY_BRANCH` | `My_App`, `feature/x` |

The web service and its port default to `nginx` and `80`; change them with `DEPLOY_WEB_SERVICE`
and `DEPLOY_WEB_PORT` in the server settings.

## Environments

List the branch and the label that becomes its hostname in `$DEPLOY_CONFIG_DIR/<repo>/environments`:

```
# <branch> <label>
main     my-app
release  my-app-acc
```

With `DEPLOY_ENV_HOST={name}.example.com`, `main` is served at `https://my-app.example.com` (and
at its preview hostname). Labels are lowercase letters, digits and single dashes. Compared with a
preview, an environment:

- **is never removed by accident:** `prune`, `remove <repo>`, `remove --all` and a deleted branch
  or closed pull request keep it. Only `compose-deploy remove <repo> <branch>` removes it, data
  included. Take the branch out of the file and it is a preview again from its next deploy.
- **is dumped before every deploy**, if it has a `dump` service.
- **gets its own hostname** in `DEPLOY_URL`.

`deploy` makes a symlink `$DEPLOY_ROOT/<label>` to the instance; `nginx-config` adds
`DEPLOY_ENV_HOST` as a second `server_name` to the same block. So still no reload. One certificate
must cover both patterns, for example `*.preview.example.com` and `*.example.com` together. A
hostname of the `DEPLOY_ENV_HOST` shape that no other block names exactly gets a 502 if no
environment has that label.

## Dumps

How to dump belongs to the app: a service `dump` in `compose.deploy.yml`, in profile `dump` so
`up` leaves it alone. Its stdout is the dump. For PostgreSQL:

```yaml
  dump:
    image: postgres:17
    profiles: [dump]
    environment:
      PGPASSWORD: ${DB_PASSWORD}
    command: pg_dump -h db -U app -Fc app
```

Anything works the same way: `mysqldump -h db ...`, or `tar -C /data -cf - .` with a volume
mounted at `/data:ro`. It runs as `docker compose run --rm -T --no-deps dump`, in the app's network.

- **When:** before every deploy of an environment (after the pull, while the old version still
  runs), and on `compose-deploy dump <repo> <branch>`, by hand or from cron.
- **Where:** `$DEPLOY_BACKUP_ROOT/<repo>--<branch>/<UTC time>-<sha>.dump`. The newest
  `DEPLOY_KEEP_DUMPS` are kept, manual ones included. Copy them off the server if the data matters.
- **Failure:** a failed or empty dump stops the deploy; the old version keeps running. Without a
  `dump` service, or with nothing running, the deploy goes ahead without one. To deploy anyway,
  stop the environment (`docker compose -p my-app--main stop`) and run the deploy job again.

## Server settings

In `/etc/compose-deploy.env` (elsewhere: set `DEPLOY_SETTINGS`):

| setting | default | |
|---|---|---|
| `DEPLOY_PREVIEW_HOST` | (required) | hostname pattern; `{name}` becomes `<repo>--<branch>` |
| `DEPLOY_SSL_CERT`, `DEPLOY_SSL_KEY` | | wildcard certificate, for `nginx-config` |
| `DEPLOY_ROOT` | `/srv/deploys` | one directory per instance |
| `DEPLOY_CONFIG_DIR` | `/srv/deploy-config` | per repo: `.env`, `htpasswd`, `environments`, files |
| `DEPLOY_BACKUP_ROOT` | `/srv/deploy-backups` | dumps, one directory per instance |
| `DEPLOY_KEEP_DUMPS` | `14` | dumps kept per instance |
| `DEPLOY_ENV_HOST` | (none) | hostname pattern for environments, e.g. `{name}.example.com` |
| `DEPLOY_WEB_SERVICE` | `nginx` | compose service that serves HTTP |
| `DEPLOY_WEB_PORT` | `80` | port that service listens on |
| `DEPLOY_HELPER_IMAGE` | `alpine` | used to delete root-owned files |

`DEPLOY_PREVIEW_HOST` can be `{name}.preview.example.com`, `{name}-preview.example.com`,
`pr-{name}.example.com`, ... After changing it, `DEPLOY_ENV_HOST`, `DEPLOY_ROOT` or a
certificate, install `compose-deploy nginx-config` again and reload nginx.

## Good to know

- **Names:** `My_App` and `feature/Login` give `my-app--feature-login`. Names over the DNS limit
  of 63 characters are shortened with a hash.
- **Pull before stop:** if pulling the new images fails, the old version keeps running.
- **Data:** volumes survive redeploys; only `remove` and `prune` delete them (an environment's only
  `remove <repo> <branch>`).
- **Images:** old images are removed from the server on redeploy and remove, not from your registry
  (on GHCR, private packages count towards your storage).
- **Client IP:** the app sees `127.0.0.1` as proxy, with `X-Forwarded-For`, `-Proto` and `-Host`.
  Trust `127.0.0.1` in your framework, or it may generate `http://` links.
- **IPv6:** the generated config listens on `[::]` too; remove those lines without IPv6.
- **Stale socket:** after a hard crash a leftover socket keeps that instance's nginx from starting.
  Every deploy removes it, so pushing again fixes it.
- **Small servers:** every instance runs its whole stack, healthchecks included. Check often only
  while starting (`start_interval`, with a long `interval`), and let `prune` clean up forgotten previews.
