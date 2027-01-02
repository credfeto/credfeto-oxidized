# credfeto-oxidized

[Oxidized](https://github.com/ytti/oxidized) on VM `oxidized.lan` (192.168.150.32): hourly configuration
backups of the network devices, committed to git and pushed to the private repo
`dnyw4l3n13/network-config`.

## Deploy

On the VM, as root:

```sh
git clone https://github.com/credfeto/credfeto-oxidized.git /root/credfeto-oxidized
cd /root/credfeto-oxidized
cp example.env .env
./update
```

The first `./update` creates two SSH key pairs in `DATA_DIR/keys` and prints the public keys:

- `devices_ed25519.pub`: add it to the read-only `backup` user on each device in `oxidized/router.db`.
- `deploy_ed25519.pub`: add it to `dnyw4l3n13/network-config` as a deploy key **with write access**.

Devices are listed in `oxidized/router.db` as `name:model`, the name being the management DNS name, which
Oxidized resolves itself; there is no ip column (Oxidized ignores anything there that isn't an IP address and
resolves the name instead). Settings are in `oxidized/config`. Edit them here and run `./update` again;
it runs `oxidized/check-router-db` first and refuses a `router.db` that doesn't fit the csv source map.

## Scheduled updates

`update` installs and enables `oxidized-update.timer`, which runs `update` as root through `oxidized-update.service` once an hour, at a fixed minute with no random delay. Nothing else updates the containers.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new `update` once.
2. Pulls the images (`docker compose pull`), runs `docker compose up -d --remove-orphans`, which recreates only the containers whose image or config changed, and prunes the replaced images. A run with nothing new recreates nothing.
3. When run by hand, or when the checkout is at a commit `update` has not applied yet (`oxidized-firewall-sync.timer` pulls it too), also refreshes the runtime config in `DATA_DIR` (after `oxidized/check-router-db`) and runs `firewall/configure`.
4. Records the commit it applied in `/var/lib/oxidized-update/update-applied-head` (root-owned, outside `DATA_DIR`) as its last step, so a run that fails sets up the host again on the next run. The first run with no such file sets up the host once.
5. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `update`, the timer and `oxidized-firewall-sync` all hold `/run/oxidized-update.lock`, so no two of them pull the checkout at once: a manual run while another holds it stops with an error, a timer run waits up to 2 minutes and is then skipped, and a firewall sync that finds it held is skipped. When the checkout is not owned by root, `update` runs git as the checkout's owner, so the scheduled pull leaves no root-owned files in the checkout.

| Variable        | Required | Default                               | Description                                                             |
|-----------------|----------|---------------------------------------|-------------------------------------------------------------------------|
| `UPDATE_MINUTE` | No       | minute of `WATCHTOWER_SCHEDULE`, `00` | Minute past each hour (`0`-`59`) at which `oxidized-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old `WATCHTOWER_SCHEDULE` still in `.env` (`0 52 * * * *` or `52 * * * *` gives minute `52`), so the host keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs on the hour. A value that is not a single minute (`*/5`, a list, `60`) makes `update` fail and asks for `UPDATE_MINUTE`. After changing `UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer, as root:

```sh
cd /root/credfeto-oxidized
./update
systemctl list-timers oxidized-update.timer
journalctl -u oxidized-update.service --since -1d
```

## Host firewall

`update` runs `firewall/configure`, which locks the host's egress down with one nftables table, `inet oxd_egress`, built and loaded by `firewall/egress`:

| Chain        | Traffic                     | Allowed                                                                                                                                                                                     |
|--------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `host_out`   | host -> anywhere            | DNS to the fleet's DNS servers, NTP to the router, HTTPS to the proxies, journald uploads to monitoring, GitHub, ghcr.io, Docker Hub, Cloudflare, chaotic-aur, pkgstats, the Arch WKD, ICMP |
| `docker_fwd` | containers -> outside world | DNS, HTTPS to the proxies, SSH to the devices in `oxidized/router.db`, GitHub over SSH (the backup push), Docker Hub and Cloudflare (left from Watchtower)                                  |

Ingress needs nothing extra: no ports are published, and SSH is left to the host's base configuration. A device added to `oxidized/router.db` is allowed by the next `./update`; `firewall/egress` re-resolves the device names every 10 minutes (keeping the last good answer if a name doesn't resolve), so an address change needs no `./update`.

The whole table, address sets included, is replaced in a single `nft -f` transaction: a refresh never makes firewalld reload, and a ruleset that fails to load leaves the previous one in place. firewalld keeps the host's base zones and never sees this table.

Two timers keep it current:

- `oxidized-egress-refresh.timer` (30 seconds after boot, then every 10 minutes) rebuilds the table's address sets for destinations without a stable address: names resolved from DNS (a name that does not resolve keeps its last good addresses), plus GitHub's and Cloudflare's published ranges (`firewall/github-egress-ranges` and `firewall/cloudflare-egress-ranges`). It only loads the table when it differs from the loaded one.
- `oxidized-firewall-sync.timer` (every 15 minutes) pulls the checkout and re-runs `firewall/configure` when anything under `firewall/` changed since the commit it last applied. Container, compose and device list changes are applied by `oxidized-update.timer` (see [Scheduled updates](#scheduled-updates)).

The `Repo: Update egress ranges` workflow regenerates the two range files daily and commits any change to main, refusing a list that has shrunk by more than a fifth.

`OXIDIZED_FIREWALL_ENFORCE` in `.env` is the only switch. Unset or anything other than `true` is observation mode: every rule is in place, but traffic that matches none of them still flows and is logged with the prefix `oxd-egress-unmatched:` or `oxd-egress-docker-unmatched:` (rate-limited to 30 a minute). Run in observation mode first and check the journal for anything legitimate that is not covered:

```sh
sudo journalctl -k --since -1d | grep -E 'oxd-egress(-docker)?-unmatched'
```

then set `OXIDIZED_FIREWALL_ENFORCE=true` and run `./update`. To see the live egress rules:

```sh
sudo nft list table inet oxd_egress
```

## Build Status

| Branch  | Status                                                |
|---------|-------------------------------------------------------|
| main    | [![Build: Pre-Release][pre-release-img]][pre-release] |
| release | [![Build: Release][release-img]][release]             |

## Changelog

View [changelog][changelog].

## Contributing

See [contributing guidelines][contributing].

## Security

See [security policy][security].

## Licence

This project is licensed under the [MIT Licence][licence].

[changelog]: CHANGELOG.md
[contributing]: CONTRIBUTING.md
[licence]: LICENSE
[pre-release-img]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-pre-release.yml/badge.svg
[pre-release]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-pre-release.yml
[release-img]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-release.yml/badge.svg
[release]: https://github.com/credfeto/cs-template/actions/workflows/build-and-publish-release.yml
[security]: SECURITY.md
