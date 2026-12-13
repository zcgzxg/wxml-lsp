# scripts

## Overview
用于在仓库之外组装自包含原生 `wxml-lsp` 运行时布局的 Shell 安装与打包脚本：把已编译的 `wxml-lsp` 二进制与 `assets.lock.json` 中声明的固定版本 TypeScript typings 配对。

## Interface
- `[install-native.sh:--root]` CLI 选项 `--root DIR` 设置安装根目录（默认：`${WXML_LSP_HOME:-$HOME/.local/share/wxml-lsp}`）。
- `[install-native.sh:--binary]` CLI 选项 `--binary FILE` 设置 release 二进制路径（默认：`<repo>/target/release/wxml-lsp`）。
- `[install-native.sh:--assets]` CLI 选项 `--assets FILE` 设置资产锁文件路径（默认：`<repo>/assets.lock.json`）。
- `[install-native.sh:--help]` CLI 选项 `-h` / `--help` 调用 `usage` 并以 `0` 退出。
- `[install-native.sh:WXML_LSP_HOME]` 未提供 `--root` 时，用作默认安装根目录的环境变量。
- `[install-native.sh:HOME]` `--root` 与 `WXML_LSP_HOME` 都未设置时，用于默认根目录（`$HOME/.local/share/wxml-lsp`）的环境变量。
- `[install-native.sh:usage]` 向 stdout 打印 CLI 用法与选项。
- `[install-native.sh:die]` 向 stderr 打印 `error: <msg>` 并以 `1` 退出。
- `[install-native.sh:cleanup]` `EXIT` trap 处理函数，删除 `$tmp` 并保留退出状态。
- `[install-native.sh:printf]` 成功时向 stdout 打印安装摘要和 `export WXML_LSP_BIN="<root>/bin/wxml-lsp"`。

## Invariants
- `[install-native.sh:set]` 以 `set -euo pipefail` 和 `umask 022` 运行。
- `[install-native.sh:root]` 安装根目录用 `realpath -m` 规范化；不得为 `/` 或 `$HOME`，必须位于 `$repo_root/` 之外，且不得包含控制字符、`"`、`$`、`` ` `` 或 `\`。
- `[install-native.sh:tool]` 要求 `PATH` 中有 `python3`、`curl`、`tar`、`sha256sum`、`mktemp`、`install` 和 `realpath`。
- `[install-native.sh:assets]` 资产锁路径 `$assets` 必须是已存在的常规文件。
- `[install-native.sh:binary]` release 二进制 `$binary` 必须是已存在的可执行常规文件。
- `[install-native.sh:schemaVersion]` `assets.lock.json` 必须是 JSON 对象，`schemaVersion == 1`，且 `assets` 列表非空。
- `[install-native.sh:NAME]` 资产 `name` 必须匹配 `^[A-Za-z0-9][A-Za-z0-9._+-]*$`。
- `[install-native.sh:url]` `tarball.url` 必须以 `https://` 开头且不含空白字符。
- `[install-native.sh:size]` `tarball.size` 必须是正整数（不含 bool）。
- `[install-native.sh:SHA]` `tarball.sha256` 必须匹配 `^[0-9a-f]{64}$`。
- `[install-native.sh:PKG]` `packageRoot` 必须匹配 `^[A-Za-z0-9._+-]+(?:/[A-Za-z0-9._+-]+)*$`，不得为 `bin` 或以 `bin/` 开头，且在所有资产中唯一。
- `[install-native.sh:STRIP]` `upstream.stripPrefix` 必须匹配 `^[A-Za-z0-9._+-]+/$`（恰好一层目录）。
- `[install-native.sh:manifest]` 解析出的 TSV 清单 `$manifest` 必须非空。
- `[install-native.sh:actual_size]` 解压前，下载的 tarball 字节数必须与固定的 `size` 一致。
- `[install-native.sh:actual_sha]` 解压前，下载的 tarball 的 `sha256sum` 必须与固定的 `sha256` 一致。
- `[install-native.sh:unpack]` 解压出的 tarball 目录必须非空，且至少安装了一个资产（`installed -gt 0`）。
- `[install-native.sh:typings]` 安装后 `$root/typings/miniprogram-api-typings/index.d.ts` 必须存在。
- `[install-native.sh:install]` 安装后 `$root/bin/wxml-lsp` 必须可执行。

## Side Effects
- `[install-native.sh:mktemp]` 通过 `mktemp -d` 创建临时目录 `$tmp`，并在 `EXIT` 时通过 `cleanup` 删除。
- `[install-native.sh:curl]` 通过 `curl -fL --retry 2 --retry-delay 2 --connect-timeout 20` 以 HTTPS 下载到 `$tmp/$name/$name.tgz`。
- `[install-native.sh:tar]` 以 `--no-same-owner --strip-components=1` 把每个已校验的 tarball 解压到 `$tmp/$name/unpack`。
- `[install-native.sh:mv]` 在 `$root` 下创建父目录，删除已有的 `$root/$package_root`（`rm -rf`），并把 `$unpack` 移动到 `$root/$package_root`。
- `[install-native.sh:install]` 创建 `$root/bin`，并以 `0755` 权限把 `$binary` 安装到 `$root/bin/wxml-lsp`。
- `[install-native.sh:engine_removed]` 若旧的 `$root/engine` 存在，向 stderr 输出提示。
- `[install-native.sh:printf]` 向 stdout 写入下载进度、安装摘要和 `export WXML_LSP_BIN=...`。

## Verification
- Run: `cargo test --workspace --all-features`
