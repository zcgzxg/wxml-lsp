# WXML LSP Zed 扩展（本地开发）

最后更新：2026-11-20。

## Overview

面向 WXML 的最小化、仅限本地使用的 Zed 扩展，提供：

- `WXML` 语言（`languages/wxml/`），包含高亮、括号、缩进，以及对 `{{...}}` / `<wxs>` 内容的 JavaScript 注入；
- `wxml-lsp` 语言服务器条目，启动本地构建的 `wxml-lsp --stdio` 二进制。

扩展 id 为 `wxml-lsp`，显示名为 `WXML LSP`。这样可避免与 Marketplace 上仅含语法的 `wxml` 扩展冲突，后者可能自动更新并覆盖本地开发扩展。

它**不会**下载或安装语言服务器，也没有发布到 Zed 扩展市场。

## Interface

- Rust 扩展 crate `zed-wxml` v0.0.1（`edition = "2024"`、`publish = false`、`crate-type = ["cdylib"]`），依赖 `zed_extension_api = "0.7.0"` [`editors/zed/Cargo.toml:package`, `editors/zed/Cargo.toml:lib`, `editors/zed/Cargo.toml:dependencies`]
- Zed 扩展清单 `id = "wxml-lsp"`、`name = "WXML LSP"`、`version = "0.0.1"`、`schema_version = 1` [`editors/zed/extension.toml:id`]
- 语法 `grammars.wxml` 固定在 `https://github.com/BlockLune/tree-sitter-wxml` 的 rev `1cc1761c8c11cacab5516dbe64e20ee689aa4428` [`editors/zed/extension.toml:grammars.wxml`]
- 语言服务器 `language_servers.wxml-lsp` 注册给 `["WXML", "JavaScript", "TypeScript", "TSX", "JSON"]`，`language_ids` 映射为 `"WXML" -> "wxml"`、`"JavaScript" -> "javascript"`、`"TypeScript" -> "typescript"`、`"TSX" -> "typescriptreact"`、`"JSON" -> "json"` [`editors/zed/extension.toml:language_servers.wxml-lsp`, `editors/zed/extension.toml:language_servers.wxml-lsp.language_ids`]
- 面向 `initialize.initializationOptions` 的 JSON Schema（draft 2020-12），接受可选的 `apps` 数组（默认 `[]`，`maxItems: 64`），元素为 `#/$defs/app`（`root` 必填；可选 `projectRoot`、`tsconfig`、`dependencies`）[`editors/zed/initialization-options.schema.json:properties.apps`, `editors/zed/initialization-options.schema.json:$defs.app`]
- 扩展源码实现：[./src/README.md](./src/README.md)

## Invariants

- 独立的 `[workspace]` 表使 `zed-wxml` 与仓库根工作区隔离，以便进行 `wasm32-wasip2` 组件构建 [`editors/zed/Cargo.toml:workspace`]
- release profile 强制 `opt-level = "s"`、`lto = true`、`codegen-units = 1`、`strip = "symbols"` [`editors/zed/Cargo.toml:profile.release`]
- `initialization-options.schema.json` 在根对象与 `#/$defs/app` 上都强制 `additionalProperties = false`，要求 `root`，把 `apps` 与 `dependencies` 各限制为最多 64 项，并把 `#/$defs/relativeDirectory` 限制为 1..4096 个码点；不得带绝对路径/盘符/UNC 前缀、`..`、中间的 `.`、空段、结尾分隔符（`./` 除外），也不得含控制/零宽/双向字符 [`editors/zed/initialization-options.schema.json:additionalProperties`, `editors/zed/initialization-options.schema.json:$defs.app.required`, `editors/zed/initialization-options.schema.json:$defs.relativeDirectory`]
- schema 中记录了由服务器强制执行的初始化不变量：规范化后的应用根必须唯一，`workspace ⊇ projectRoot ⊇ root`，显式 `tsconfig` 与 `dependencies` 必须位于 `projectRoot` 内，每个依赖必须有 `package.json`，逃逸出范围的 symlink 会被拒绝 [`editors/zed/initialization-options.schema.json:description`]
- 运行时二进制解析与环境变量转发的不变量由 [./src/README.md](./src/README.md) 描述（必须设置 `WXML_LSP_BIN`、按宿主机操作系统校验绝对路径、转发的 `Command.env` 为空）

## Side Effects

- 构建/安装时，Zed 会拉取 `tree-sitter-wxml`，并把语法与 Rust crate 编译为 WebAssembly（`grammars/` 与 `target/`，均已 gitignore）[`editors/zed/extension.toml:grammars.wxml`]
- 运行时，`WxmlExtension` 查询宿主机平台/环境，通过 `worktree.which` 检查 `WXML_LSP_BIN`，并把二进制的 basename 记录到 stderr（见 [./src/README.md](./src/README.md)）

## 前置条件

- 支持扩展 API 0.7 的 Zed（稳定版 Zed 1.28.1 支持 0.6.0–0.7.0；较旧的 Zed 0.205.x 也支持 0.7.0）。
- 带有 `wasm32-wasip2` 的 Rust 工具链。Zed 构建开发扩展时会安装该 target；若 Rust 不是通过 rustup 安装的，需要自行提供该 target。
- 用于编译 tree-sitter 语法的 `wasi-sdk`（已用 wasi-sdk 34 测试）。Zed 通常会自动下载，这需要网络访问。若要复用已有安装，请把 `WASI_SDK_PATH` 设为包含 `bin/clang` 的目录。
- 本仓库构建出的 `wxml-lsp` 二进制。
- 若需类型感知功能：已安装的原生 `wxml-lsp` 包，含其固定版本的 TypeScript 引擎与类型资产。不需要 Node.js；扩展本身从不选择后端，该决定由 `wxml-lsp` 负责。

## 1. 构建语言服务器

在仓库根目录执行：

```bash
cargo build -p wxml-lsp
# or, for a smaller/faster binary:
cargo build -p wxml-lsp --release
```

二进制位于 `target/debug/wxml-lsp` 或 `target/release/wxml-lsp`。

后端选择属于 `wxml-lsp`，而不属于本扩展。扩展以 `--stdio` 启动该二进制，且**不**转发任何环境变量。特别是，它不会转发旧的 Node 变量 `WXML_TYPE_BACKEND`、`WXML_BACKEND_DIR` 或 `WXML_NODE`，也不会转发已移除的 Node 时代调优变量 `WXML_ANALYZE_TIMEOUT_MS` 和 `WXML_TEMPLATE_CHECK`；原生包不需要其中任何一个，设置它们也没有效果。

## 2. 安装开发扩展

1. 打开 Zed。
2. 运行命令面板操作 `zed: install dev extension`。
3. 选择此目录：`editors/zed`。

这是扩展 id `wxml-lsp`（显示名 `WXML LSP`）的标准安装路径。Zed 会构建扩展并注册 `WXML` 语言。首次构建需要网络访问以拉取语法与 Rust 依赖，并需要用于编译语法的 `wasi-sdk`。使用 `zed: open log`（或用 `zed --foreground` 重启）查看扩展/服务器的启动日志。

预期结果：扩展显示为已安装的开发扩展，且打开 `.wxml` 文件时状态栏显示 `WXML`。若构建失败，请检查到语法仓库的网络访问、`wasm32-wasip2` target 和 `wasi-sdk`（或指向包含 `bin/clang` 目录的 `WASI_SDK_PATH`）。

隔离 user-data-dir 冒烟测试（历史证据见 tag `pre-slim-20261120`）只证明 Zed 能加载 wasm、注册 WXML 并启动服务器；它**不能**替代这一标准安装步骤。

### 手动开发安装与语法构建

本地测试时，也可以不走 GUI 流程，而是把扩展放成开发 symlink/索引：

```text
~/.local/share/zed/extensions/installed/wxml-lsp -> <repo>/editors/zed
```

并让 `index.json` 把 `wxml-lsp` 标记为 `dev = true`，同时包含 WXML 语言条目。这是等价的手动开发安装，不能替代对标准 UI 流程的验证。放置后重启 Zed，并在启动 Zed 的 shell 中导出 `WXML_LSP_BIN`；见第 3 节。

Zed 通常在 `install dev extension` 期间构建固定版本的语法。若要用 wasi-sdk 34 复现真实的语法产物，请在 `BlockLune/tree-sitter-wxml` 的检出（rev `1cc1761c8c11cacab5516dbe64e20ee689aa4428`）中执行：

```bash
$WASI_SDK_PATH/bin/clang --target=wasm32-wasip1 -Os -fPIC -shared \
  -I src src/parser.c src/scanner.c \
  -Wl,--export=tree_sitter_wxml -Wl,--allow-undefined \
  -o <repo>/editors/zed/grammars/wxml.wasm
```

该产物约 23,806 B；`editors/zed/grammars/` 已被 gitignore。隔离冒烟测试使用的就是这个产物。标准流程仍由 Zed 自己构建语法。

## 3. 让扩展指向服务器

在 Zed 继承的环境中导出绝对路径，然后重启 Zed：

```bash
export WXML_LSP_BIN=/absolute/path/to/wxml-lsp/target/debug/wxml-lsp
```

扩展从 Zed 的 shell 环境（`Worktree::shell_env`）读取该变量，而不是从项目读取。Zed 启动之后在终端中设置的值不可见，需要从该环境重新启动 Zed。

`WXML_LSP_BIN` 是**唯一**受支持的来源。没有 worktree `target/...` 探测，也没有 `PATH` 查找。打开不受信任的项目本身不会让扩展运行由项目控制的可执行文件。

扩展只从 shell 环境读取 `WXML_LSP_BIN`。它不转发任何环境变量，已移除的 Node 变量 `WXML_TYPE_BACKEND`、`WXML_BACKEND_DIR`、`WXML_NODE`、`WXML_ANALYZE_TIMEOUT_MS` 和 `WXML_TEMPLATE_CHECK` 对原生服务器没有效果。

`Worktree::shell_env` 仍包含 Zed 的 shell 环境。若启用了 direnv 且项目的 `.envrc` 已被明确允许，则该 `.envrc` 是一个 shell 环境来源，可以设置 `WXML_LSP_BIN`。允许 `.envrc` 本身就会执行项目代码，因此运行 `direnv allow` 之前请先审查该文件；扩展只校验最终得到的路径。

`src/lib.rs` 强制执行的规则：

- 值必须非空，且是**宿主机操作系统**下的绝对路径：
  - Windows：`C:\tools\wxml-lsp.exe`、`C:/tools/wxml-lsp.exe`，或 UNC 路径，如 `\\server\share\wxml-lsp.exe` / `//server/share/wxml-lsp.exe`。POSIX `/...` 路径会被拒绝，包括 `/C:/...`；相对盘符的 `C:foo` 和单独的 `C:` 也会被拒绝。
  - Linux/macOS：`/usr/local/bin/wxml-lsp`。Windows 盘符路径和 UNC 路径会被拒绝。
- 以分隔符结尾的路径会被拒绝（`/opt/wxml-lsp/`、`C:\tools\`、`\\server\share\`）；路径必须指向一个文件。
- 不得包含 `..` 路径组件。
- 它必须存在且可执行。该检查由 Zed 宿主的 `Worktree::which` 执行；WASM 沙箱自己从不读取或执行该文件。其结果会再用同样的宿主机操作系统规则校验一次。
- 若值缺失、与宿主机操作系统不匹配或无效，扩展返回错误，语言服务器**不会**启动。它**不会**回退到任何其他位置。

宿主机操作系统来自 `zed::current_platform().0`。路径校验有意基于字符串：扩展编译为 `wasm32-wasip2`，其路径 API 采用 POSIX 语义，在 Windows 宿主机上会误判 Windows 盘符/UNC 路径。

## Server environment

扩展**不**向语言服务器命令转发任何环境变量：`Command.env` 为空。`WXML_LSP_BIN` 由扩展自己读取，不会透传。

旧的 Node 变量 `WXML_TYPE_BACKEND`、`WXML_BACKEND_DIR` 和 `WXML_NODE`，以及已移除的 Node 时代调优变量 `WXML_ANALYZE_TIMEOUT_MS` 和 `WXML_TEMPLATE_CHECK`，都从不会被注入。原生服务器不读取它们，因此设置它们没有效果；见 [crates/wxml-lsp/src/main.rs](../../crates/wxml-lsp/src/main.rs)。

`Command.env` **不是**脱敏边界：Zed 在拉起语言服务器时仍会合并完整的 shell 环境，因此即使扩展没有添加任何变量，其他已导出的变量仍可能对该进程可见。

<a id="mini-program-roots-initialization-options"></a>
## 小程序根目录（初始化选项）

**无需任何配置。** 不设置 `lsp.wxml-lsp.initialization_options`（或使用 `null`、`{}`、`{ "apps": [] }`），服务器就会进入惰性工作区模式：

- LSP 工作区根来自 `rootUri` 或第一个 `workspaceFolders` 根；
- 打开 WXML 文件时，从该文件向上遍历，找到最近的 `app.json`；
- 最近的 `tsconfig.json` 独立地从同一文件向上遍历找到（它可以位于 `app.json` 之上）；
- 项目根是工作区根；源码收集从已发现的项目标识目录和已挂载的工作区包开始；
- 工作区包的源码从根 `package.json` 的 `workspaces` 字段或 `pnpm-workspace.yaml` 发现；只有在应用包的 dependencies/devDependencies/peerDependencies 中点名的包才会挂载进类型快照；
- 没有配置路由的模板，只要相邻存在同名（basename 相同）的 `.ts` 或 `.js`，仍会被处理；所有者推断为 `Page` 或 `Component`。

这使得 worktree 中无需 `.zed/settings.json`，并且即使生成的页面不在 `app.json` 中也能工作。

只有想固定项目边界时才使用显式 `apps`：

```json
{
  "lsp": {
    "wxml-lsp": {
      "initialization_options": {
        "apps": [{ "root": "." }]
      }
    }
  }
}
```

每个显式应用条目都需要一个 `root` 字符串。可选的 `projectRoot` 默认为该条目的 `root`：

| 字段 | 含义 |
| --- | --- |
| `root` | 包含该小程序 `app.json` 的目录 |
| `projectRoot` | 类型后端的项目目录；与任何后端选择环境变量无关 |
| `tsconfig` | 可选的、相对工作区的 `tsconfig.json`；默认为 `projectRoot/tsconfig.json`，不向上搜索祖先目录 |
| `dependencies` | 工作区包目录；其源码加入类型快照，其 `package.json` 的 exports 成为 TypeScript 路径别名 |

路径相对于 **LSP 工作区根**，而不是 `.zed` 目录。面向用户的选项摘要和双应用示例位于根目录的 [`README.md`](../../README.md)；本文件只记录扩展特有的规则与失败模式。

显式模式不做向上发现。若应用导入了自身目录之外的工作区包，请把 `projectRoot` 提升到它们的共同祖先，并逐个列出每个包：

```json
{
  "lsp": {
    "wxml-lsp": {
      "initialization_options": {
        "apps": [
          {
            "root": "apps/miniprogram/src",
            "projectRoot": ".",
            "tsconfig": "apps/miniprogram/tsconfig.json",
            "dependencies": ["packages/api", "packages/shared"]
          }
        ]
      }
    }
  }
}
```

每个依赖都必须包含 `package.json`。其 `exports` 映射成为 TypeScript `paths` 别名（`"./*": "./src/*/index.ts"` 变为 `"name/*"`），其源文件加入应用的类型后端快照。请列出应用导入的每个工作区包；不会扫描 `node_modules`，也不做包图推断。所列的源码仍受常规的文件数、字节数和排除目录限制。

规则与失败模式：

- 惰性模式下，`app.json` 和 `tsconfig.json` 都是可选的。使用最近的 `tsconfig.json`，且不展开 solution 风格的 `references`。缺少 `app.json` 不会禁用 hover；由相邻脚本决定能否推导出视图。
- 显式模式下，`root`、`projectRoot`、`tsconfig` 和每个依赖目录都必须存在。规范化后，包含关系必须满足 `workspace ⊇ projectRoot ⊇ root`，且显式 `tsconfig` 与依赖必须位于 `projectRoot` 内。绝对路径、`..` 组件和 symlink 逃逸会被拒绝。重复的规范化应用根会被拒绝。
- 最多接受 64 个显式应用，每个应用最多 64 个依赖；每个路径限制为 4096 个 UTF-8 字节。依赖的 `package.json` 限制为 256 KiB，至多 512 个 export 条目。
- 无效的显式配置会让 `initialize` 以 `-32602` 失败；不会静默回退到其他应用。有效目录中缺失或格式错误的 `app.json` 会继续走现有的项目问题报告路径。
- 显式模式不会扫描嵌套的 `app.json` 文件，也不会向上搜索最近的 `tsconfig.json`。该模式下，生成目录和工作区包既不会被自动忽略，也不会被自动发现；请明确列出想要的根与依赖。
- 惰性模式只扫描已发现的应用包及其声明的工作区依赖，排除 `node_modules`、`dist` 和构建产物。工作区源码预算为 8192 个文件 / 总计 32 MiB / 每个文件 16 MiB。显式模式使用单应用默认值 2048 个文件 / 总计 16 MiB；当 `projectRoot` 等于 LSP 工作区根时，适用工作区预算。
- 文档 URI 选择最长匹配的应用目录。稳定的 `projectId` 值隔离各应用的状态，后端相对路径基于所选应用的 `projectRoot`。
- 位于应用目录之外但在某个 `projectRoot` 之内的共享文件，保留当前活动所有者，或使用唯一所有者。存在多个所有者而没有活动所有者时是有歧义的；服务器不会猜测。这并不提供完整的多工作区支持或跨应用依赖图。

服务器只在启动时读取这份配置。**修改后请重启语言服务器**；根目录变更不会实时生效。这遵循 [Zed 的 initialization-options 生命周期](https://zed.dev/docs/configuring-languages#possible-configuration-options)。

[initialization-options JSON Schema](initialization-options.schema.json) 只描述内层的 `initialization_options` 值，而不是整个 `.zed/settings.json` 文件。不要用该 schema 替换 Zed 的设置 schema。它描述 JSON 结构；文件系统是否存在、规范化后的包含关系、symlink 检查和 UTF-8 字节上限由服务器强制执行。默认的惰性模式无需迁移。只有想固定项目边界时才使用显式 `apps`，然后重启服务器。显式模式的决策与权衡见 [ADR-0006](../../docs/adr/0006-explicit-mini-program-roots.md)。

## 与 JavaScript/TypeScript 语言服务器共存

扩展把 `WXML`、`JavaScript`、`TypeScript`、`TSX` 和 `JSON` 语言注册给 `wxml-lsp` 服务器。它不会替换或配置已有的 JS/TS 语言服务器；两个服务器共存。关联的脚本与 JSON 缓冲区会发送到同一个 `wxml-lsp` 进程，因此未保存的脚本编辑无需等待保存即可用于模板分析。

要对 WXML 禁用该服务器：

```json
{
  "languages": {
    "WXML": {
      "language_servers": ["!wxml-lsp"]
    }
  }
}
```

## 编辑器体验说明

- `line_comments = []` 是有意为之：WXML 没有行注释语法，因此 Zed 对 `editor::ToggleComments` 使用 `block_comment`（`<!-- ... -->`）。
- `block_comment.prefix = " "` 会给块注释内部的续行加一个前导空格。
- 括号列表同时包含 `{{`/`}}` 与 `{`/`}`。输入单个 `{` 可能自动补全为 `{}`；若这造成妨碍，请从 `languages/wxml/config.toml` 中移除 `{` 这一对。

## 已知限制

- 仅限本地扩展：没有市场发布，没有服务器下载，也没有自动后端发现。
- 语法是第三方的 [BlockLune/tree-sitter-wxml](https://github.com/BlockLune/tree-sitter-wxml)，固定在修订版 `1cc1761c8c11cacab5516dbe64e20ee689aa4428`（ABI 15）。`languages/wxml/` 中的查询已用 `tree-sitter 0.25.8` 针对该修订版验证。真实的 wasi-sdk 34 构建产物（约 23,806 B）已在隔离冒烟测试中加载，但 Zed 的自动语法构建和可视化高亮仍未确认。
- 0.7.0 扩展 API 没有 `zed::log` 模块；扩展用 `eprintln!` 记录日志，Zed 会把它转发到自己的 stderr。使用 `zed --foreground` 查看详细日志。
- `Worktree::which` 在文档中被描述为 `PATH` 查找；支持绝对路径是在 Zed 1.28.1 中验证过的实现细节。若未来的 Zed 改变该行为，扩展可能无法启动；它从不回退到其他位置。
- 未确认：标准的 `zed: install dev extension` UI 流程、hover/definition 结果的内容、真实语法查询质量、Windows/macOS 宿主机、多 worktree 或远程项目，以及长时间运行的服务器生命周期。

## Verification

- Run: `cargo test --locked`（在 `editors/zed` 下执行）

在此目录下执行（独立工作区，不改动仓库根）：

```bash
cargo fmt --all -- --check
cargo check --all-targets --locked
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo build --target wasm32-wasip2 --locked
cargo build --target wasm32-wasip2 --release --locked
```

最后两条命令需要 `wasm32-wasip2` target。Zed 在 `install dev extension` 期间执行同样的构建。

历史快照（2026-11-20）：六条命令全部通过；`cargo test --locked` 报告 25 个通过（1 个测试套件）。构建出的扩展 wasm 为 7,635,738 B（debug）和 238,672 B（release）；真实语法产物约 23,806 B（已 gitignore）。
