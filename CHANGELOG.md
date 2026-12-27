# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [2.0.35] - 2026-12-27

### Security

- **`glpi/glpi:11.0.14` was rebuilt upstream**; the pin moved from `sha256:3fbcedb93b63…` to `sha256:69dbbebb482f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.34] - 2026-12-20

### Security

- **`glpi/glpi:11.0.14` was rebuilt upstream**; the pin moved from `sha256:667b24b1a6a3…` to `sha256:3fbcedb93b63…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.33] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`glpi/glpi:11.0.14` was rebuilt upstream**; the pin moved from `sha256:e84d5e3478f8…` to `sha256:667b24b1a6a3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.32] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:221c31c85c22…` to `sha256:a106fece95d9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.31] - 2026-12-14

### Security

- **`glpi/glpi:11.0.14` was rebuilt upstream**; the pin moved from `sha256:0a9ed79170c5…` to `sha256:e84d5e3478f8…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.30] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.29] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.28] - 2026-12-07

### Security

- **`glpi/glpi:11.0.14` was rebuilt upstream**; the pin moved from `sha256:013ef7bef646…` to `sha256:0a9ed79170c5…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [2.0.27] - 2026-12-03

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

- **`glpi/glpi:11.0.13` moved to `glpi/glpi:11.0.14`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:3142de550b6c…` to `sha256:221c31c85c22…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.26] - 2026-11-29

### Security

- **`glpi/glpi:11.0.13` was rebuilt upstream**; the pin moved from `sha256:9bcedc76763f…` to `sha256:66e14a3be8ab…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.25] - 2026-11-29

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:a8992b5e5404…` to `sha256:3142de550b6c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.24] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.23] - 2026-11-23

### Security

- **`glpi/glpi:11.0.13` was rebuilt upstream**; the pin moved from `sha256:2ccf03228a61…` to `sha256:9bcedc76763f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.22] - 2026-11-21

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:5e73baf8179b…` to `sha256:a8992b5e5404…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.21] - 2026-11-15

### Security

- **`glpi/glpi:11.0.13` was rebuilt upstream**; the pin moved from `sha256:98016a131e1d…` to `sha256:2ccf03228a61…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.20] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.19] - 2026-11-13

### Changed

- **`glpi/glpi:11.0.12` moved to `glpi/glpi:11.0.13`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:d1891ede5a55…` to `sha256:5e73baf8179b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.18] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.0.17] - 2026-11-08

### Security

- **The time zone step in the README keeps the root password off the command line.** It ran `mariadb -uroot -p"$MARIADB_ROOT_PASSWORD"` inside the database container, where the host's `ps` shows the password while the client runs: the client blanks its copy only after parsing it, and its length still shows. It now sets `MYSQL_PWD` for that one command. Fleet conformance reads the shell blocks of README.md and docs/ from now on; this line had been outside what it read.

## [2.0.16] - 2026-11-08

### Security

- **`glpi/glpi:11.0.12` was rebuilt upstream**; the pin moved from `sha256:3f5ee7453145…` to `sha256:29525a4c236f…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.15] - 2026-11-08

### Security

- **The database password is no longer on any command line.** The backup loop ran `mariadb-dump -p"…"`, and `glpi-restore-database.sh` handed the password to `docker exec -e MYSQL_PWD=…`. Both put the value in a process's arguments, and every user on the host reads those with `ps`: `/proc/<pid>/cmdline` is world-readable, and the host sees every container's processes. The client overwrites its copy once it has parsed it, but only after it was readable, and the overwrite leaves the password's length on show as a row of `x`. Now the client reads `MYSQL_PWD` from its environment, set inside the container, and the password never leaves the backups container. Verified on the pinned `mariadb:11.4`: it reads the variable (a wrong value is refused with 1045) and prints no warning. CI proves it on every run: one backup is held open by a table lock while every command line on the runner and in the backups container is read, and a sampler reads every command line on the runner for the whole suite. Neither may contain the password, compared through a file so the value is never printed.

## [2.0.14] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.13] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.12] - 2026-11-01

### Security

- **`glpi/glpi:11.0.12` was rebuilt upstream**; the pin moved from `sha256:8a805373e36a…` to `sha256:3f5ee7453145…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.11] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.10] - 2026-10-28

### Changed

- **`glpi/glpi:11.0.11` moved to `glpi/glpi:11.0.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.9] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:250e1609e93c…` to `sha256:d1891ede5a55…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.8] - 2026-10-25

### Security

- **`glpi/glpi:11.0.11` was rebuilt upstream**; the pin moved from `sha256:21fd8f65a751…` to `sha256:5faf2b2621ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.7] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.6] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.5] - 2026-10-22

### Security

- **`glpi/glpi:11.0.11` was rebuilt upstream**; the pin moved from `sha256:f5c5de01a5d2…` to `sha256:21fd8f65a751…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.4] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.3] - 2026-10-18

### Security

- **`glpi/glpi:11.0.11` was rebuilt upstream**; the pin moved from `sha256:45572164994c…` to `sha256:f5c5de01a5d2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.2] - 2026-10-17

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:1292844148b3…` to `sha256:250e1609e93c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.1] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Removed

- **`GLPI_TIMEZONE` is gone, and the README says where GLPI's time zones are set.** The variable reached the container as `TIMEZONE`, which neither the Elestio image nor GLPI's own reads, so it never changed anything. GLPI sets time zones itself once its database user can read MariaDB's zone names; "Time zones" in the README gives the two commands, both run against a live stack before they were written down.

## [2.0.0] - 2026-10-11

Read [From 1.x to 2.0.0](README.md#from-1x-to-200-move-glpis-data-first) before updating: GLPI's data has to be moved
into its volume with the 1.x stack still running, and `update.sh` will not cross to 2.0.0 without `--allow-major`.

### Fixed

- **GLPI's data is in the `glpi-data` volume, and the backups hold it.** From 1.0.0 to 1.9.x the volume was mounted at
  `/var/www/html/glpi`. That is where Elestio's own compose file keeps the host side of the mount, and it was taken for
  the container side: the GLPI image never reads it. GLPI keeps its config (with `glpicrypt.key`, which decrypts the
  passwords it stores), uploaded files, marketplace and logs under `/var/glpi`, which the image declares as a volume, so
  Docker gave it an anonymous one. The data archives held an empty directory, every check passed on them because each
  only asked whether the archive opened, and a `docker compose down` followed by `up` would have started GLPI on a new,
  empty volume. `glpi-data` is now mounted at `/var/glpi` in GLPI and in the backups service.
  `glpi-move-data-into-volume.sh` carries an existing installation across and refuses to finish unless `glpicrypt.key`
  and the file count match on both sides.
- **The data restore refuses an archive that does not hold the data directory.** A 1.x archive holds
  `/var/www/html/glpi`; restoring one would have cleared `/var/glpi` and put nothing back.

### Security

- **GLPI moves from 11.0.8 to 11.0.11, which is three security releases.** 11.0.9, 11.0.10 and 11.0.11 fix
  High-severity issues: stored XSS in ticket actors and in form illustration import, an authorization bypass in massive
  actions, and privilege escalation through user cloning. Elestio never built those versions, going from 11.0.8 straight
  to 12.0.0, so the only way to them was another image.

### Changed

- **The image is `glpi/glpi`, GLPI's own, instead of `elestio/glpi`.** Elestio's image is built on top of it with the
  same entrypoint, paths and user, so nothing in the stack changes shape; the difference is that GLPI publishes every
  release.
- **GLPI installs itself on first start and migrates its schema on every image update.** The service is given the
  database (`GLPI_DB_HOST`, `GLPI_DB_PORT`, `GLPI_DB_NAME`, `GLPI_DB_USER`, `GLPI_DB_PASSWORD`, all taken from the values
  the stack already has), which the image needs for both. Without it the web installer appeared on first start and an
  image update left the schema behind. Over a database that already holds GLPI it never reinstalls: with its config
  missing, it stops with an error instead.
- **The freshness check follows GLPI 11.** 12.0.0 replaces CSRF tokens with header checks, breaks plugins written for
  11, and rebuilds the knowledge base in a one-way migration; that belongs in a major release of this template.

### Added

- **The upgrade drill proves the move.** CI installs GLPI with the previous release, moves its data with the shipped
  script, upgrades, and requires the same `glpicrypt.key`, a file written before the upgrade, no reinstall, and the
  schema at the image's version. The backup test requires `config_db.php` and `glpicrypt.key` in the data archive and
  the same key after a restore.

## [1.9.3] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.9.1] - 2026-10-02

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:70cc072b29b4…` to `sha256:1292844148b3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.8.6] - 2026-09-23

### Fixed

- **The restore scripts had never been run by CI, and could not have been.**
  They carried the database name, user and backup directory as literals, found
  their containers with a name filter that misses them under any `-p` but the
  default. The data restore ran `docker exec -it`, which refuses to start
  without a terminal, and cleared the directory with `rm -rf dir/*`, which
  leaves every dotfile of the newer state in place. Both scripts now take every
  path, name and credential from the running backups container, accept the
  backup file name as an argument, stop the application while they work and
  start it again whatever happens, and CI runs them: a marker written after a
  backup must be gone once that backup is restored, for the database and for
  the application data.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.8.5] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.4] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:65ad406b90f2…` to `sha256:70cc072b29b4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-09-16

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:80494b981069…` to `sha256:65ad406b90f2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-09-10

### Fixed

- **The archive is read back before it is called a backup.** The library
  tarball was renamed into place on tar's exit code alone. That code has never
  been a statement about whether the file it produced opens, and the gap is not
  theoretical: an archive truncated after tar had already exited still carries
  exit status 0, and the old condition promoted it, logged `Data backup OK`, and
  pruned older archives around it. Measured on a bench in the image this sidecar
  actually runs — a good archive passes, a blocked destination is refused by
  either condition, and a truncated one is caught only by the read-back.

  One `tar -tzf` between the write and the rename now decides it. The database
  dump is untouched: it is written as `pg_dump | gzip` under `set -o pipefail`,
  where a failure at either end of the pipe already fails the pipeline and
  nothing is renamed.

  Found by a new rule in [fleet-ops](https://github.com/heyvaldemar/fleet-ops)
  that asserts this property across every repository, written after one loop
  turned out to be missing it. Eighteen were.

## [1.8.1] - 2026-09-10

### Security

- **`mariadb:11.4` was rebuilt upstream**; the pin moved from `sha256:611a2fcc5fa7…` to `sha256:80494b981069…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for MariaDB.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.0] - 2026-09-02

### Fixed

- **A file changing while the data archive is written no longer marks
  the backup as failed.** GNU `tar` exits 1 when a live application
  touched a file mid-read; the archive is complete and usable. The loop
  now treats exit 1 as success (noting it in the log line) and only a
  real `tar` failure (exit 2) produces `FAILED`. CI's archive check now
  reads the file name from the `backup OK` log line instead of racing an
  archive that may still be being written.

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **GLPI bumped 10.0.10 → 11.0.8** (major bump, back up before pulling
  and let GLPI run its migration on first start). **MariaDB moved from
  the EOL 11.2 short-term line to 11.4 LTS. Traefik bumped 3.2 → 3.7**
  (3.2's Docker client cannot talk to Docker Engine 29).
- **All three images pinned by `tag@sha256:digest`.**
- **Credentials untracked from git.** The tracked `.env` carried
  generated-looking database passwords. Rotate them if reused.

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block); `.env` carries only secrets, hostnames, and
  deliberate overrides. Backup-loop variables escaped (`$$VAR`).
- README rebuilt to the fleet evaluator-first structure.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + GLPI and Traefik release lag); deploy-and-test that boots the
  full stack with ephemeral credentials and requires the front page to
  answer through Traefik.

### Fixed

- Shellcheck findings in both restore scripts.

[Unreleased]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.35...HEAD
[2.0.35]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.34...v2.0.35
[2.0.34]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.33...v2.0.34
[2.0.33]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.32...v2.0.33
[2.0.32]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.31...v2.0.32
[2.0.31]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.30...v2.0.31
[2.0.30]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.29...v2.0.30
[2.0.29]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.28...v2.0.29
[2.0.28]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.27...v2.0.28
[2.0.27]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.26...v2.0.27
[2.0.26]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.25...v2.0.26
[2.0.25]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.24...v2.0.25
[2.0.24]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.23...v2.0.24
[2.0.23]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.22...v2.0.23
[2.0.22]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.21...v2.0.22
[2.0.21]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.20...v2.0.21
[2.0.20]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.19...v2.0.20
[2.0.19]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.18...v2.0.19
[2.0.18]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.17...v2.0.18
[2.0.17]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.16...v2.0.17
[2.0.16]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.15...v2.0.16
[2.0.15]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.14...v2.0.15
[2.0.14]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.13...v2.0.14
[2.0.13]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.12...v2.0.13
[2.0.12]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.11...v2.0.12
[2.0.11]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.10...v2.0.11
[2.0.10]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.9...v2.0.10
[2.0.9]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.8...v2.0.9
[2.0.8]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.7...v2.0.8
[2.0.7]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.6...v2.0.7
[2.0.6]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.9.3...v2.0.0
[1.9.3]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.9.2...v1.9.3
[1.9.2]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.9.1...v1.9.2
[1.9.1]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.9.0
[1.8.5]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.1]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/glpi-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
