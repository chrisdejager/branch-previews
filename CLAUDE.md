# CLAUDE.md

Context for working on this repository. User-facing docs are in README.md (setup) and
docs/reference.md (details); this file explains **why** things are the way they are, what bit us,
and how to test.

## What this is

compose-deploy: deploys Git branches of Docker Compose apps on a single VPS that already runs
production sites behind nginx. Every branch gets a preview hostname; branches named on the server
(like `main`) are environments with a fixed hostname, dumps and protection against removal.
A GitHub workflow in the app repo tells the server "deploy branch X at commit Y"; the server
pulls the images and starts them with Docker Compose. Hard requirements from the author:

- **nginx is never reloaded** after the one-time setup (production sites share the server), except
  once when installing a version that changes `nginx-config`. Never per app, branch or environment.
- **Nothing is built on the server.** Images come from a registry, built by the app's own CI.
- **Nothing app-specific is configured on the server**, except an optional per-repo config dir.
- Keep it simple: one Bash script, one small reusable workflow, one nginx server block.

## Layout

- `bin/compose-deploy`: the whole server side (deploy, remove, list, logs, prune, dump, nginx-config, ssh).
- `.github/workflows/deploy.yml`: reusable workflow (`on: workflow_call`). It does not run in
  this repo itself. App repos call it after their own build job. It only does SSH: it sends
  `compose.deploy.yml` and runs `deploy <repo> <branch> <sha>`, or `remove` on branch delete.
- `README.md`: what it is and the setup, kept short. `docs/reference.md`: triggers, per-app
  config, environments, dumps, server settings, good to know.
- `examples/`: `ci.yml` (build + deploy job), `ci-inline.yml` (same without the reusable
  workflow), `deploy-caller.yml`, `compose.deploy.yml` (with a `dump` service),
  `compose-deploy.env` (server settings).

## Design decisions and why

- **Unix sockets instead of Traefik or a generated nginx config.** The host nginx has one regex
  `server_name` that captures `{name}` and proxies to `$DEPLOY_ROOT/$deploy_instance/sock/nginx.sock`.
  A new instance is just a new socket file, so no reload is needed. Traefik was considered:
  it needs the Docker socket (root-equivalent) and is an extra daemon. Generating nginx confs
  per deploy would need reloads and sudo.
- **Socket via an extra server block in the app's own nginx container.** The script writes
  `socket.conf` (listen on `/sock/nginx.sock`, proxy to `127.0.0.1:$DEPLOY_WEB_PORT`) and mounts
  it into `conf.d/`. The app's own nginx config stays untouched. nginx creates unix sockets with
  mode 0666, so the host nginx (`www-data`) can connect without permission tricks.
- **Generated compose override** (`override.yml` per instance): `build: !reset null`,
  `ports: !reset []`, `restart: unless-stopped` for every service, and the socket mounts for the
  web service. This lets one VPS run many branches without port clashes.
- **Names are `<repo>--<branch>`.** `slug()` turns every run of non-alphanumerics into one dash,
  so a slug never contains `--`, which makes `--` an unambiguous separator (needed for
  `compose-deploy remove <repo>`). Names are shortened with a hash so the DNS label stays at most 63 chars,
  taking into account any characters that share the label with `{name}` in `DEPLOY_PREVIEW_HOST`.
- **`DEPLOY_PREVIEW_HOST` is a pattern with `{name}`**, for example `{name}.preview.example.com` or
  `{name}-preview.example.com`. The nginx regex is derived from it.
- **Password protection is optional, per repo.** If `$DEPLOY_CONFIG_DIR/<repo>/htpasswd` exists,
  deploy copies it into the instance dir. nginx checks for that file per request
  (`if (-f ...) { set $deploy_auth "Protected"; }` + `auth_basic $deploy_auth`), so it can be
  turned on and off without a reload.
- **Config per repo** in `$DEPLOY_CONFIG_DIR/<repo>/`: `.env` is used both for compose
  interpolation (`--env-file`) and, if the app wants, as `env_file:`. Per-branch overrides were
  deliberately left out for now (maybe later: `.env.<branch>`).
- **Variables for compose.deploy.yml:** `DEPLOY_SHA`, `DEPLOY_URL`, `DEPLOY_CONFIG`,
  `DEPLOY_NAME`, `DEPLOY_REPO`, `DEPLOY_BRANCH`. Server settings also use the `DEPLOY_`
  prefix but are not exported, so they don't reach compose.
- **Deploy order:** extract to `src.new`, validate, pull all images while the old version still
  runs (a failed pull changes nothing), then `down` (volumes kept), swap, `up --no-build --pull never`.
- **Deleting goes through a container** (`rootrm`), because containers write root-owned files.
- **SSH key is restricted** with `restrict,command="/usr/local/bin/compose-deploy ssh"`. `cmd_ssh`
  splits `SSH_ORIGINAL_COMMAND` with globbing off and only allows `deploy` and `remove <repo> <branch>`.
  The deploy user is in the `docker` group, which is effectively root, so this matters.
- **Environments are previews with a fixed hostname, not a second mechanism.** A branch listed in
  `$DEPLOY_CONFIG_DIR/<repo>/environments` (`<branch> <label>`) keeps its `<repo>--<branch>`
  instance, volumes and preview hostname; `deploy` adds a symlink `$DEPLOY_ROOT/<label>`
  → `<instance>`, and `DEPLOY_ENV_HOST` is a second `server_name` regex in the same nginx block,
  capturing into the same `$deploy_instance`, so one path scheme serves both. Loops over
  `"$DEPLOY_ROOT"/*/` skip symlinks. One block means one certificate: it must cover both patterns
  (a certificate can hold several wildcards), so there are no separate certificate settings. So turning
  a running preview into an environment needs no data migration, and adding one needs no reload.
  The symlink is the single source of truth for "is an environment" (`env_link_of`).
  Only a person on the server can make one: the CI key cannot write the config dir.
- **Labels never contain `--`, preview names always do.** The environment regex excludes `--`, so a
  preview hostname never resolves to a label, and a label can't collide with an instance directory.
- **The URL on the pull request is a commit status**, not a GitHub Deployment: the workflow posts a
  `deploy` status with the URL as `target_url`. Deployments via `environment:` need environments,
  which GitHub Free doesn't offer for private repositories; a status works on every plan with
  `statuses: write`. Without that permission the step only warns, so existing callers don't break.
- **Environments are only removed on purpose:** `prune`, `remove <repo>`, `remove --all` and the CI
  `remove` go through `remove_preview`, which skips them with a note (CI gets success, so deleting
  the branch doesn't fail a job). Only `remove <repo> <branch>` by a person removes one.
- **One instance per branch.** Branches whose names clean up to the same slug (`Main`, `main-`) would
  share `<repo>--main`; `deploy` and the CI `remove` refuse a branch that doesn't match `.meta`, so
  such a branch can't overwrite or delete an environment. `remove_instance` also refuses a name
  without `--`: an empty slug once made it delete all of `DEPLOY_ROOT`.
- **Dump before every deploy of an environment**, database-agnostic and defined by the app: a
  service `dump` in `compose.deploy.yml`, in profile `dump` so `up` ignores it; its stdout is the
  dump (`run --rm -T --no-deps dump`, with the running version's compose file). It runs after the
  pull and before `down`; a failed or empty dump stops the deploy before anything stops. Nothing
  running (or no `dump` service): deploy without a dump, with a note, so a crashed environment can
  still be fixed by a push. Dumps are named `<UTC time>-<old sha>.dump` so they sort by time;
  `DEPLOY_KEEP_DUMPS` kept. v1 had a one-line `$CONFIG_DIR/<repo>/dump` file of compose arguments
  (no quoting, server-side config); it was replaced because how to dump belongs to the app.
  The override gives `dump` `build`/`ports` resets but no `restart` (it is a one-off `run --rm`).
- **Pull requests are a second trigger, not a second mechanism.** On `pull_request` the workflow
  takes `head_ref` and `pull_request.head.sha` (GitHub's own `ref_name` is `<n>/merge` and `sha`
  the merge commit, which the pull request does not show), and `closed` removes like `delete`.
  Callers that want fewer CI minutes trigger on `main` + pull requests instead of every push.
  Fork pull requests are skipped in the job's `if`: they get no secrets.
- **Earlier versions built images in the reusable workflow** (GHCR push, jq to extract `build:`
  sections). That was removed on purpose: building is the app's job. Don't add it back.

## Pitfalls we hit

- A wildcard `server_name *.example.com` in an existing nginx config **always wins over a regex**.
  The README tells users to check for it.
- In nginx, `return` runs in the rewrite phase, before the access phase, so a test location with
  `return 200` never asks for basic auth. Test auth with `proxy_pass`.
- `docker compose config` fails when an `env_file` does not exist (it only exists on the server).
  `config --services` does not check it; `config --no-interpolate` does not either.
- `!reset` in compose overrides needs Compose v2.24 or newer.
- `http2 on;` needs nginx 1.25.1 or newer.
- A stale `nginx.sock` after a hard crash prevents nginx in that container from starting;
  every deploy removes it first.

## How to test without a server

There is no test suite yet. What was used during development:

- `bash -n bin/compose-deploy` for syntax.
- **nginx end to end:** run three nginx instances with custom `-c` configs: an "app" on
  `127.0.0.1:8081`, a "container" nginx using the generated `socket.conf` (socket path adjusted),
  and the host config from `compose-deploy nginx-config` (self-signed cert, `[::]` and `http2` lines
  removed when needed). Then `curl -k --noproxy '*' --resolve <host>:443:127.0.0.1 ...`.
  Check: 200 for a public preview, 401/200 with an `htpasswd`, 502 with the
  "not running" message for an unknown name, 301 on port 80.
- **Compose logic:** source the functions from `bin/compose-deploy` (from `DEPLOY_PREVIEW_HOST=` up to
  `cmd_deploy()`), build a fake instance dir with `.meta` and `src/compose.deploy.yml`, call
  `write_override` and inspect `dc <name> config --format json` with jq (no build/ports left,
  socket mounts present, `${DEPLOY_SHA}` and `.env` values interpolated). This needs no Docker daemon.
- **Script logic** (deploy, dump, environments, prune, remove): a stub `docker` on `PATH` that logs
  its calls, fakes `compose config/ps/exec/up/down` and does the helper container's `rm` itself;
  settings in a scratch `DEPLOY_SETTINGS` with every directory in a temp dir. Let the stub's `up` bind
  the socket (`cd` into `sock/` first: AF_UNIX paths max out at 108 chars), or each deploy waits 30s.
  Cases worth keeping: dump before `down`, failing/empty dump and failing `ps` stop the deploy,
  rotation, prune/remove/CI remove keep an environment, `Main` vs `main`, an empty branch slug.
- **ShellCheck:** `docker run --rm -v "$PWD:/mnt:ro" koalaman/shellcheck:stable /mnt/bin/compose-deploy`.
- Not tested yet: a real run on GitHub Actions and real containers on a server.

## Open items

- Do one real end-to-end deploy before announcing the repo.
- Maybe later: per-environment config (`.env`, `htpasswd`) for prod secrets; a `restore` command;
  per-branch `.env.<branch>`, a ShellCheck/CI workflow for this repo, automated tests
  for the nginx and compose checks above.

## Conventions

- Everything in the repo is in English.
- `OWNER` in README.md and examples/ is a deliberate placeholder for the reader's own GitHub
  user. Don't replace it with the real user.
- The project was called `branch-previews` (command `preview`, `PREVIEW_` variables) up to `v1`.
  `v2` renamed it to `compose-deploy`, because `main` deploys (environments) made previews only one
  of its two uses. README and examples refer to `@v2` and to
  `raw.githubusercontent.com/OWNER/compose-deploy/v2/...`. The v1 upgrade section was dropped from the
  README once the only v1 user had upgraded.
- Variables use the `DEPLOY_` prefix, never `COMPOSE_`: Docker Compose reads `COMPOSE_*` itself.
- Keep the script dependency-free beyond bash, coreutils, flock, tar, docker.
- Prefer the simplest solution that keeps the hard requirements above.
