# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Firewall: the reverse proxies' Servers VLAN addresses are no longer allowed, only their DMZ ones
- Firewall: the reverse proxies' DMZ VLAN addresses are allowed alongside their Servers VLAN ones
- Host egress lockdown (`firewall/configure`), observe-only until `OXIDIZED_FIREWALL_ENFORCE=true`
### Added
- router.db: back up the office-24port switch (office-24port-main.network.lan)
- Oxidized stack (docker compose + watchtower) backing up the MikroTik switches hourly
### Fixed
- update: firewall sync takes the ./update lock before its pull, so the two pulls never race
- router.db names devices by DNS name, no ip column; ./update refuses one the csv map can't use
- Oxidized crash-loop on 0.38.1: disable oxidized-web via `extensions` instead of `rest: false`
- The egress script takes a lock and uses a unique temp file so concurrent runs no longer fail
- `./update` re-runs itself after `git pull`, so update script changes take effect on the same run
- update: create the local backup repo with `main` as HEAD so the push goes to main, not master
- update: key comments use `uname -n` (Arch has no `hostname` binary)
- GitHub push failing with "invalid or unknown remote ssh hostkey": ship GitHub's SSH host keys
- update: a timer run sets up the host for any commit not yet applied, not only its own pull
### Changed
- Switches backed up by their VLAN 27 DNS names; the egress firewall resolves router.db hosts
- All containers use `restart: always` instead of `unless-stopped`, so they come back after a reboot
- Host egress firewall is one atomic nftables table (`inet oxd_egress`), not firewalld policies
- Egress ranges workflow uses the shared commit action instead of git-auto-commit-action
- Replaced Watchtower with oxidized-update.timer, which runs ./update hourly at UPDATE_MINUTE (#22)
### Deprecated
### Removed
### Deployment Changes

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.
Changes should be moved from [Unreleased] into here as they are merged into the appropriate
release branch
-->

## [0.0.0] - Project created