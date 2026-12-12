# scripts

## Overview
Shell installation and packaging scripts for assembling a self-contained native `wxml-lsp` runtime layout outside the repository, pairing the compiled `wxml-lsp` binary with pinned TypeScript typings declared in `assets.lock.json`.

## Interface
- `[install-native.sh:--root]` CLI option `--root DIR` sets the install root (default: `${WXML_LSP_HOME:-$HOME/.local/share/wxml-lsp}`).
- `[install-native.sh:--binary]` CLI option `--binary FILE` sets the release binary path (default: `<repo>/target/release/wxml-lsp`).
- `[install-native.sh:--assets]` CLI option `--assets FILE` sets the asset lock path (default: `<repo>/assets.lock.json`).
- `[install-native.sh:--help]` CLI option `-h` / `--help` invokes `usage` and exits `0`.
- `[install-native.sh:WXML_LSP_HOME]` Environment variable used as default install root when `--root` is not supplied.
- `[install-native.sh:HOME]` Environment variable used for default root (`$HOME/.local/share/wxml-lsp`) when `--root` and `WXML_LSP_HOME` are unset.
- `[install-native.sh:usage]` Prints CLI usage and options to stdout.
- `[install-native.sh:die]` Prints `error: <msg>` to stderr and exits `1`.
- `[install-native.sh:cleanup]` `EXIT` trap handler that removes `$tmp` and preserves exit status.
- `[install-native.sh:printf]` Prints install summary and `export WXML_LSP_BIN="<root>/bin/wxml-lsp"` to stdout on success.

## Invariants
- `[install-native.sh:set]` Runs with `set -euo pipefail` and `umask 022`.
- `[install-native.sh:root]` Install root is canonicalized with `realpath -m`, must not be `/` or `$HOME`, must be outside `$repo_root/`, and must not contain control chars, `"`, `$`, `` ` ``, or `\`.
- `[install-native.sh:tool]` Requires `python3`, `curl`, `tar`, `sha256sum`, `mktemp`, `install`, and `realpath` in `PATH`.
- `[install-native.sh:assets]` Asset lock path `$assets` must exist as a regular file.
- `[install-native.sh:binary]` Release binary `$binary` must exist as a regular executable file.
- `[install-native.sh:schemaVersion]` `assets.lock.json` must be a JSON object with `schemaVersion == 1` and a non-empty `assets` list.
- `[install-native.sh:NAME]` Asset `name` must match `^[A-Za-z0-9][A-Za-z0-9._+-]*$`.
- `[install-native.sh:url]` `tarball.url` must start with `https://` and contain no whitespace.
- `[install-native.sh:size]` `tarball.size` must be a positive integer (excluding bool).
- `[install-native.sh:SHA]` `tarball.sha256` must match `^[0-9a-f]{64}$`.
- `[install-native.sh:PKG]` `packageRoot` must match `^[A-Za-z0-9._+-]+(?:/[A-Za-z0-9._+-]+)*$`, must not be `bin` or start with `bin/`, and must be unique across assets.
- `[install-native.sh:STRIP]` `upstream.stripPrefix` must match `^[A-Za-z0-9._+-]+/$` (exactly one directory).
- `[install-native.sh:manifest]` Parsed TSV manifest `$manifest` must be non-empty.
- `[install-native.sh:actual_size]` Downloaded tarball byte count must match pinned `size` before extraction.
- `[install-native.sh:actual_sha]` Downloaded tarball `sha256sum` must match pinned `sha256` before extraction.
- `[install-native.sh:unpack]` Extracted tarball directory must be non-empty and at least one asset must be installed (`installed -gt 0`).
- `[install-native.sh:typings]` `$root/typings/miniprogram-api-typings/index.d.ts` must exist after install.
- `[install-native.sh:install]` `$root/bin/wxml-lsp` must be executable after installation.

## Side Effects
- `[install-native.sh:mktemp]` Creates temporary directory `$tmp` via `mktemp -d` and deletes it on `EXIT` via `cleanup`.
- `[install-native.sh:curl]` Performs HTTPS downloads via `curl -fL --retry 2 --retry-delay 2 --connect-timeout 20` into `$tmp/$name/$name.tgz`.
- `[install-native.sh:tar]` Extracts each verified tarball into `$tmp/$name/unpack` with `--no-same-owner --strip-components=1`.
- `[install-native.sh:mv]` Creates parent directories under `$root`, removes any existing `$root/$package_root` (`rm -rf`), and moves `$unpack` to `$root/$package_root`.
- `[install-native.sh:install]` Creates `$root/bin` and installs `$binary` to `$root/bin/wxml-lsp` with mode `0755`.
- `[install-native.sh:engine_removed]` Emits a note to stderr if legacy `$root/engine` exists.
- `[install-native.sh:printf]` Writes download progress, install summary, and `export WXML_LSP_BIN=...` to stdout.

## Verification
- Run: `cargo test --workspace --all-features`
