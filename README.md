# Scoop App Translations

[![Tests](https://github.com/QZLin/scoop-app-trans/actions/workflows/ci.yml/badge.svg)](https://github.com/QZLin/scoop-app-trans/actions/workflows/ci.yml) [![Sync manifests](https://github.com/QZLin/scoop-app-trans/actions/workflows/sync-winscp-trans.yml/badge.svg)](https://github.com/QZLin/scoop-app-trans/actions/workflows/sync-winscp-trans.yml)

A [Scoop](https://scoop.sh) bucket for application translations and language
packs. Currently, it contains WinSCP translation manifests synced from
[QZLin/winscp-trans](https://github.com/QZLin/winscp-trans). Translations for
other applications are welcome.

## Installation

Add this bucket:

```pwsh
scoop bucket add trans https://github.com/QZLin/scoop-app-trans
```

Browse [bucket](bucket) for available translation manifests. Install the target
application first, then install its translation from this bucket. Requirements
may vary by application.

### WinSCP example

Install WinSCP and its Simplified Chinese translation:

```pwsh
scoop bucket add extras
scoop install extras/winscp
scoop install trans/winscp-chs
```

Run `scoop search winscp-` to find other WinSCP translation languages.

The translation version must match the installed WinSCP version. Translations
are copied into WinSCP's `Translations` directory. For a global WinSCP
installation, install the translation globally as well using `scoop install -g`.

## WinSCP manifest synchronization

The [Sync WinSCP manifests workflow](https://github.com/QZLin/scoop-app-trans/actions/workflows/sync-winscp-trans.yml)
copies all `winscp-*.json` files from `QZLin/winscp-trans`'s `main` branch into `bucket/`
and commits changes to this repository's `master` branch. It validates the
manifests before replacing existing files, removes translations no longer
present upstream, and skips commits when nothing has changed. Manifests for
other applications are preserved.

Synchronization runs on:

- A manual **Run workflow** action (`workflow_dispatch`).
- A `repository_dispatch` event with type `sync-winscp-trans`.
- A push to `master` that changes `.github/workflows/sync-winscp-trans.yml`.

There is no scheduled synchronization. External dispatch callers need a token
with write access to this repository. The `sync-winscp-trans` branch is
intentionally empty; the workflow is maintained on `master`.

## Contributing

To add translations for other applications, submit a pull request with the
manifest in `bucket/`. Follow Scoop's [App Manifests documentation](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests)
and describe any application dependencies or version requirements.

For changes to WinSCP translation manifests, contribute to
[QZLin/winscp-trans](https://github.com/QZLin/winscp-trans) so that subsequent
synchronization retains your changes. For bucket documentation or workflow
changes, open an issue or pull request in this repository.
