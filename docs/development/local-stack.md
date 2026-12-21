# Local ecosystem

This stack includes Sablier and uses the same separate app groups and session tiers as production. Use a Docker daemon that is not already managed by another Sablier instance: lifecycle discovery is daemon-wide even though groups are project-qualified. See [on-demand applications](../reference/sablier.md) for cold-start checks and the disposable smoke test.

Run from the Athenaeum checkout, with the Quacktuaries, Bernoulli, SRS, Statistically Speaking and Peeper checkouts beside it. Requires Docker Engine, Compose 2.24.4+ (for the local port override), and Python 3.

```bash
ops/local-stack init
ops/local-stack up --build --wait
ops/local-stack ps
```

Open `https://localhost:8443/`. Caddy creates a local CA; accept its certificate in your test browser or import only `.state/local/edge/data/caddy/pki/authorities/local/root.crt`. Do not share the neighboring private key. Nothing is added to the system trust store automatically.

To reach the stack from another device, set `SITE_DOMAIN` to a name that device resolves for this machine and `LOCAL_BIND` to the matching address in `.state/local/compose.env`, for example the machine's tailnet name and tailnet IP, then run `ops/local-stack up --wait`. The stack then answers only at `https://<name>:<port>/`: sign-in checks the origin, so `localhost` stops working until both settings are removed. The address must exist when Docker starts the edge container.

```bash
curl --cacert .state/local/edge/data/caddy/pki/authorities/local/root.crt \
  https://localhost:8443/
```

Initialization preserves existing data, keys, and settings, and appends only settings a newer stack introduced (such as Bernoulli's key and image). Check `.state/local/compose.env` for your saved ports; this workstation's existing setup uses **4384/4385**. Docker assigns addresses on the private app network.

## Work and test

```bash
ops/local-stack up --build --wait           # Rebuild changed content/app
ops/local-stack logs --tail 50
ops/local-stack config --quiet
ops/local-stack up --force-recreate --wait quacktuaries bernoulli
ops/local-stack down                        # Stop; retain all data
```

Use synthetic teacher/student names. In Quacktuaries: create a game, join as a student in another browser profile, start, inspect/sell, end, and export. In Bernoulli: create a Flip Flop session, join, flip, vote, lock, reveal, end, and export. Teacher ownership and student rejoin tokens rely on both the database and each app's session key. CSV exports are not full database backups.

The local wrapper uses a separate Compose project, loopback ports, your UID/GID, and `.state/local/` bind mounts. It does not change cloud resources or public DNS. Builds may download dependencies/images.

## The stack

| Service | Internal ports | Data | Memory limit |
| --- | --- | --- | --- |
| Caddy `edge` | 8080/8443; health 8081 | Certificate data/config | 256 MiB |
| `athenaeum` | 8080 | None | 256 MiB |
| `quacktuaries` | 8000 | Database at `/data`; temporary scratch | 1 GiB |
| `bernoulli` | 8000 | Database at `/data`; temporary scratch | 1 GiB |
| `srs` | 8000 | Database at `/data`; temporary scratch | 1 GiB |
| `statistically-speaking` | 8000 | Database at `/data`; temporary scratch | 1 GiB |
| `peeper` | 8000 | Database at `/data`; read-only model bundle at `/app/bundle`; 64 MiB of temporary scratch | 2 GiB |

All services use non-root processes, read-only root filesystems, restricted capabilities, bounded logs, and health checks. Only Caddy publishes host ports. Apps share one private `apps` network; only Caddy also joins the outbound `default` network. Docker supplies service names and addresses. This intentionally treats our apps as trusted peers. Both apps trust proxy headers on their unpublished internal ports; Caddy sets them from the public request. A new untrusted app would need a separate boundary.

Caddy redirects `/quacktuaries` to `/quacktuaries/`, `/bernoulli` to `/bernoulli/`, `/srs` to `/srs/`, `/statistically-speaking` to `/statistically-speaking/` and `/peeper` to `/peeper/`, preserves queries, and strips the prefix upstream. App links, forms, assets, and redirects include the public prefix. Cookies have a unique name, app path, and production security flags. All apps on the domain still share one browser origin.

Peeper identifies nothing without its model bundle, which is not in Git. `init` creates the empty directory `.state/local/assets/peeper/bundle`; with it empty the local Peeper still starts, and its page says the bundle is missing (production does not count that as healthy). To listen locally, build the sound-only bundle in the Peeper checkout and copy it in:

```bash
(cd ../peeper && python3 lab/pipeline/hosted_bundle.py bundle bundle-hosted)
cp -a --reflink=auto ../peeper/bundle-hosted/. .state/local/assets/peeper/bundle/
ops/local-stack up --force-recreate --wait peeper
```

A browser gives a page the microphone only over HTTPS at a name the certificate covers, so test listening at the stack's own HTTPS address.

Bind mounts require existing directories. Production also uses the filesystem UUID guard; a directory's existence alone does not prove that the block disk mounted. See [recovery](../guides/5-backup-and-recovery.md).

## Automated checks

```bash
ops/local-stack up --build --wait
ops/local-stack ps
```

This builds native development images and waits for container health checks. Run host recovery tests as described in [recovery](../guides/5-backup-and-recovery.md), and use the browser workflow below to verify routing and classroom behavior. Production ARM64 builds and Docker Hub publication are described in [manual delivery](image-builds.md).

Browser checks use `tests/browser/` and create synthetic data only:

```bash
npm ci --prefix tests/browser
npm --prefix tests/browser exec -- playwright install chromium
TEST_BASE_URL=https://localhost:4385 node tests/browser/ecosystem.mjs
ops/local-stack up --force-recreate --wait quacktuaries edge
TEST_BASE_URL=https://localhost:4385 node tests/browser/ecosystem.mjs --verify-recreated
```

Use your configured HTTPS port. The runner forces connections to loopback and verifies the generated local CA. It checks Quacktuaries' teacher/student flows, cookies, exports, static files, and persistence across replacement, plus Bernoulli's routing, redirect and project page. Local screenshots are not final style acceptance.

Use [Guide 2](../guides/2-host-setup.md) for production setup and its live HTTPS, ARM, storage and reboot checkpoints.

## Shared accounts

The always-running accounts service is registered for state, health and recovery.
Its database is under `apps/accounts/data/app.db` and its private secret file
contains the account session secret and optional Google credentials. Classroom
backups include account links and pending performance deliveries. See the
[account contract](../reference/accounts.md) and [Google setup](../development/google-login.md).
