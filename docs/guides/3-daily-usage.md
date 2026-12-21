# 3 — Daily usage

Run `athenaeumctl` from any directory in your VM SSH session. It requests sudo automatically using your administrator policy; a password prompt may appear. Use `--help` on any command. Stop at a failed command and resolve the reported cause before continuing.

## Check the site

```bash
athenaeumctl status
athenaeumctl verify
athenaeumctl docker logs quacktuaries --tail 100 -f
athenaeumctl docker logs bernoulli --tail 100
```

`status` summarizes containers, disk space and backup freshness; the same facts reach the homelab through the [host report](#host-report) without logging in. `verify` checks HTTPS, redirects, health and metadata isolation. Ctrl-C stops log following. Use `docker ps` for container details or `docker images` for configured image references.

## Publish and deploy images

On your workstation, build only the project you changed:

```fish
build athenaeum
# Or:
build quacktuaries
build bernoulli
build srs
build statistically-speaking
build peeper
```

Each project has its own version; the apps publish both standalone and hosted variants. See [image builds](../development/image-builds.md) for first versions and build checks.

After the pushes succeed, run on the VM during a break in classroom use:

```bash
athenaeumctl docker pull --deploy
athenaeumctl verify
```

This takes a verified backup, pulls images, recreates changed containers and waits for health, then recreates accounts and Sablier to re-read Google credentials, policy and the loading theme. A failed backup or pull stops before replacement. `docker pull` alone only downloads images. Existing data and the signing keys remain in place.

## Change Compose or host tools

Edit, commit and push this repository from your workstation. Then on the VM:

```bash
athenaeumctl repo sync
athenaeumctl docker deploy
athenaeumctl verify
```

`repo sync` validates and fast-forwards a clean `main` checkout. It refuses local edits, untracked files and diverged history. It does not change running containers. `docker deploy` backs up, applies Compose with already downloaded images and recreates accounts and Sablier, so credential rotation and Sablier policy/theme edits need no separate restart; use `docker pull --deploy` when downloads are also needed.

When `ops/` changes, run `athenaeumctl self update` after sync. It refreshes installed tools without restarting Docker. Source content and baked Caddy configuration require rebuilding the relevant image; Git sync alone does not publish them.

## Add a registered app

A new stateful app arrives as a Compose service, an edge route baked into a new edge image, and host-tool support. Publish the app's hosted image and the new Athenaeum images first, then during a classroom break:

```bash
athenaeumctl repo sync
athenaeumctl self update
athenaeumctl docker pull --deploy
athenaeumctl verify
```

`self update` creates the app's empty data directory and persistent signing key under `/etc/athenaeum`; it never replaces an existing key. The backup taken by `docker pull --deploy` records the new app as key-only until its first start creates a database. `verify` then probes every registered prefix.

An app with read-only assets, which today means Peeper, also gets its empty asset directory from `self update`. Fill it before `docker pull --deploy`: the app is not healthy without it, and the deploy waits for health.

## Peeper's model bundle

Peeper's sound models and species sheets are not in its image. They are a directory, built on the workstation and copied to the data disk, that the container reads and never writes: `/srv/athenaeum/assets/peeper/bundle`. It is outside `apps/`, so no backup includes it; it is rebuilt from the workstation, not restored.

On the workstation, in the Peeper checkout, make the sound-only bundle from the full one, pack it as root-owned, world-readable files, and send the archive to your login's home directory on the VM:

```fish
python3 lab/pipeline/hosted_bundle.py bundle bundle-hosted
tar -C bundle-hosted --owner=0 --group=0 --mode='u=rwX,go=rX' -cf /tmp/peeper-bundle.tar .
scp -i ~/.ssh/athenaeum-oracle /tmp/peeper-bundle.tar ubuntu@REPLACE_VM_IP:
rm /tmp/peeper-bundle.tar
```

On the VM, read the archive through once and, only if that succeeds, empty the directory, unpack into it and remove the archive:

```bash
tar -tf ~/peeper-bundle.tar > /dev/null \
  && sudo find /srv/athenaeum/assets/peeper/bundle -mindepth 1 -delete \
  && sudo tar -C /srv/athenaeum/assets/peeper/bundle -xf ~/peeper-bundle.tar \
  && rm ~/peeper-bundle.tar
```

An upload that was cut short stops at the first step with `Unexpected EOF in archive` and leaves the bundle in place as it was; send the archive again. These steps use `tar` and `scp` because the host has no `rsync`.

The archive is about 810 MB; it needs that much free on the boot volume for a moment. A first installation continues with `athenaeumctl docker pull --deploy`. To put a newer bundle in service, copy it the same way and restart the one container, outside classroom use:

```bash
sudo docker restart athenaeum-peeper-1
athenaeumctl verify
```

A stopped Peeper picks the new bundle up when it next wakes, with no restart. `https://valentemath.com/peeper/api/health` names the bundle in service and, once someone has used it, how long a five-second window takes to identify (`window_ms`).

Keep domain/email and image overrides in `/etc/athenaeum/compose.env`, backup settings in `/etc/athenaeum/recovery.json`, and secrets/data outside Git. To inspect checkout changes, use `athenaeumctl repo status` and, as its owner, `git -C /opt/athenaeum/stack diff`.

## Host report

Every 15 minutes `athenaeum-report.timer` runs `athenaeumctl report`, which overwrites one small JSON object in the backup bucket (`monitor-host.json` by default) with what Oracle's own APIs cannot see: how full `/` and `/srv/athenaeum` are, when the last backup was verified and whether the last attempt failed, the date of the last restore drill, and the state of each container. It signs the upload with the instance principal the backups already use, opens no port and adds no IAM grant. An external monitor, such as [oci-monitor](https://github.com/mr-valente/oci-monitor) in the homelab, reads it back with a separate read-only identity and turns it into a dashboard and phone alerts.

```bash
athenaeumctl report --print
sudo systemctl list-timers athenaeum-report.timer --no-pager
sudo journalctl -u athenaeum-report.service -n 5
```

The report never waits for the operation lock, so it cannot delay a backup or a deployment; while one is running it reports the containers as busy instead of half-replaced. The backup inventory ignores the object, and retention never deletes it. Each publish is one Object Storage request, about 3,000 a month, which together with the hourly backup stays inside the 50,000 the Always Free tier includes; keep the timer's cadence in step with the monitor's `INTERVAL_HOST`.

To turn the report off, set `"monitor_object": null` in `/etc/athenaeum/recovery.json` and run `athenaeumctl self update`; the installer disables the timer to match. A different object name must also be configured on the monitor and in its IAM policy.

## Routine care

Apps sleep independently after their tier's idle period without requests, 72 hours for the current light apps; the main site stays up. `status` accepts cleanly stopped apps without waking them. `verify` deliberately wakes every app and renews its idle session. Use `athenaeumctl docker logs sablier` for lifecycle failures. See [on-demand applications](../reference/sablier.md) for policy/theme edits, which any deploy applies.

Use `athenaeumctl backup` for an extra verified snapshot and `athenaeumctl list` to inspect recovery points. Monthly, check disk space, Oracle usage, Ubuntu updates, and repeat the [recovery drill](5-backup-and-recovery.md#recovery-drill-and-offsite-copy). Keep published image versions needed by backups. [Guide 5](5-backup-and-recovery.md) covers backup failures, rollback, restoration and cleanup of temporary recovery files.

## Shared accounts

The always-running accounts service is registered for state, health and recovery.
Its database is under `apps/accounts/data/app.db` and its private secret file
contains the account session secret and optional Google credentials. Classroom
backups include account links and pending performance deliveries. See the
[account contract](../reference/accounts.md) and [Google setup](../development/google-login.md).
