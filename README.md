# Scoop App Translations

[![Tests](https://github.com/QZLin/scoop-app-trans/actions/workflows/ci.yml/badge.svg)](https://github.com/QZLin/scoop-app-trans/actions/workflows/ci.yml) [![Sync manifests](https://github.com/QZLin/scoop-app-trans/actions/workflows/sync-winscp-trans.yml/badge.svg)](https://github.com/QZLin/scoop-app-trans/actions/workflows/sync-winscp-trans.yml)

A [Scoop](https://scoop.sh) bucket for WinSCP translations. Manifests are
synced from [QZLin/winscp-trans](https://github.com/QZLin/winscp-trans).

## Installation

Install WinSCP and add this bucket, then install the translation you need:

```pwsh
scoop bucket add extras
scoop install extras/winscp
scoop bucket add trans https://github.com/QZLin/scoop-app-trans
scoop install trans/winscp-chs
```

`winscp-chs` provides Simplified Chinese. Browse [bucket](bucket) for other
languages, or run `scoop search winscp-` after adding the bucket.

The translation version must match the installed WinSCP version. Translations
are copied into WinSCP's `Translations` directory. For a global WinSCP
installation, install the translation globally as well using `scoop install -g`.

## Manifest synchronization

The [Sync manifests workflow](https://github.com/QZLin/scoop-app-trans/actions/workflows/sync-winscp-trans.yml)
copies all `winscp-*.json` files from the upstream `main` branch into `bucket/`
and commits changes to this repository's `master` branch. It validates the
manifests before replacing existing files, removes translations no longer
present upstream, and skips commits when nothing has changed.

Synchronization runs on:

- A manual **Run workflow** action (`workflow_dispatch`).
- A `repository_dispatch` event with type `sync-winscp-trans`.
- A push to `master` that changes `.github/workflows/sync-winscp-trans.yml`.

There is no scheduled synchronization. External dispatch callers need a token
with write access to this repository. The `sync-winscp-trans` branch is
intentionally empty; the workflow is maintained on `master`.

## Contributing

For changes to WinSCP translation manifests, contribute to
[QZLin/winscp-trans](https://github.com/QZLin/winscp-trans) so that subsequent
synchronization retains your changes. For bucket documentation or workflow
changes, open an issue or pull request in this repository.
