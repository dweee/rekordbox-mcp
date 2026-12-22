# rekordbox-mcp fork

Upstream: https://github.com/davehenke/rekordbox-mcp

That repository has returned 404 since December 2026, so it was deleted or made
private. This fork is now maintained on its own: the "Sync and test upstream"
workflow is disabled and the upstream check is removed from
`ci/update-monitor.json`. GitHub now shows psiyer7/rekordbox-mcp as the parent,
but that is an older copy (last commit August 2025), so it is not tracked.

Base revision: `d8dce67700911b6bef84b25c5f93ae07f200a1c5`. Upstream ancestry and license attribution are retained.

Standalone Nix packaging and track relinking with explicit previews, audio inspection, backups and rollback.

## Build

```sh
nix build .#packages.<system>.<package>
```

Supported packages and native systems are listed in `nix/platforms.json`.

## CI

Native build workflows are under `.github/workflows/`. The upstream-sync caller
is installed after pinning the published reusable controller.
Darwin and Linux builds are separate where supported. See
[ci/UPSTREAM-SYNC.md](ci/UPSTREAM-SYNC.md) for upstream maintenance.
