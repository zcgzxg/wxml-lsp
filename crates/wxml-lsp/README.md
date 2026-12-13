# wxml-lsp

微信小程序 WXML 模板的语言服务器。本 crate 负责 LSP 传输、文档状态、请求路由、
project-host 集成，以及进程内类型后端适配器。生产路径中没有 Node 后端、没有 Node
进程，也没有外部引擎进程。

移除 Node 并未移除 TypeScript/JavaScript 支持：业务 `.ts`、`.js`、`.mts`、`.cts`、
`.mjs`、`.cjs` 和 `.d.ts` 输入（以及 JS JSDoc 和 TS/JSON overlay）仍由固定版本的
进程内类型引擎分析。

## Subdirectories & Boundaries

- `src`: [./src/README.md](./src/README.md) - LSP server binary/library, JSON-RPC transport, `Scheduler`, `Workspace`, `ProjectState`/`ProjectHost`, formatting/structure/static semantics/styles, and `./src/backend_tsrs/README.md`, `./src/completion/README.md`, `./src/handlers/README.md`, `./src/metadata/README.md`, `./src/semantics/README.md`
- `benches`: [./benches/README.md](./benches/README.md) - Criterion query latency benchmarks (`./benches/queries/README.md`)

## 运行

```bash
# Default: in-process type session with typings from the installed package.
# Falls back to HostOnly only when this executable is not installed as
# <package>/bin/wxml-lsp.
wxml-lsp --stdio

# Strict native: requires a verified installed layout and fails closed
# when discovery or the pinned typings are missing or mismatched.
wxml-lsp --stdio --backend native

# In-process mock backend, no project (used by the skeleton tests).
wxml-lsp --stdio --mock
```

`--backend node` 会被拒绝，报错为 `the node backend was removed; expected
native`。旧的 `WXML_NODE`、`WXML_TYPE_BACKEND`、`WXML_BACKEND_DIR`、
`WXML_ANALYZE_TIMEOUT_MS` 和 `WXML_TEMPLATE_CHECK` 变量已移除；设置它们不起任何作用。

默认的 `--stdio` 模式从 `initialize.rootUri` 打开项目（回退到
`workspaceFolders[0].uri`）。发现从 `current_exe()` 开始，并要求如下安装布局：

```text
<root>/bin/wxml-lsp
<root>/typings/                  # pinned miniprogram-api-typings
```

TypeScript 标准库内嵌在二进制中；不会安装或读取 `engine/` 目录、引擎可执行文件或
`lib*.d.ts` 目录树。

发现过程从不读取 `PATH`、工作目录或引擎覆盖变量，也从不回退到 Node。缺少安装布局时
降级为 `HostOnly`；typings 发现或摘要校验失败会在 LSP 握手前 fail-closed（失败即拒绝）。
进程内会话初始化失败或中毒时，类型功能降级为 `Unavailable`，服务器其余部分继续服务。

## 降级

- **Native**：表达式的 hover/definition/diagnostics/completion、脚本诊断、脚本文档符号
  和事件处理函数事实，均通过原位 shadow 由进程内固定版本的类型会话提供。
- **HostOnly**：模板语法、格式化、结构、事件事实和脚本符号事实继续可用；依赖会话的类型
  查询返回 `Unavailable`，并附不含路径的原因。这不是 Node 回退。
- **Degraded**：未初始化或中毒的类型会话对类型查询返回 `Unavailable`；不会伪造类型结果。
  已死亡的会话可为当前请求重建一次；第二次失败则该请求失败并丢弃会话，之后的请求可再次
  重建。
- **静态限制**（例如非字面量的 `Page(options)` 注册）返回 `Unsupported`，并附不含路径的
  原因；它们绝不会被报告为空的成功类型结果。

## 环境变量

生产路径不读取任何引擎覆盖环境变量。以下是供可选的真实类型测试门禁使用的仅测试接口：

| 变量 | 含义 |
| --- | --- |
| `TSRS_TYPINGS_ROOT` | 真实类型测试使用的固定版本 `miniprogram-api-typings` 根目录 |
| `WXML_REQUIRE_REAL_ENGINE=1` | 将缺失或不可用的 typings 门禁变为硬失败，而不是跳过 |
| `WXML_TEST_TMPDIR` | 沙箱测试使用的绝对临时根目录 |

`TSRS_TYPINGS_ROOT` 和 `WXML_REQUIRE_REAL_ENGINE` 保留了历史名称；类型引擎本身是进程内的。
`TSRS_BIN` 和 `TSRS_ASSET_ROOT` 已移除，不起任何作用。

## 架构

- `src/project_host.rs`：`ProjectHost`/`ProjectState`；真实根、`FileId`、页面/组件视图、
  脚本/JSON overlay、WXML 快照、编译选项过滤和 `PreparedView` 组装。
- `src/backend_tsrs/`：进程内类型适配器；typings 发现与布局检查、固定版本类型资产加载、
  只读虚拟文件系统、会话生命周期、shadow/查询映射、hover/definition/diagnostics/
  completion/文档符号和事件处理函数事实。
- `src/server.rs`、`src/handlers/`、`src/workspace.rs`、`src/scheduler.rs`：
  协议生命周期、文档状态、有界调度和发布屏障。
- `src/configuration.rs`、`src/styles.rs`、`src/structure.rs`、
  `src/formatting.rs`、`src/semantics/`：初始化选项、样式/资源索引、大纲、格式化和
  静态模板语义。

`run_stdio(backend)` 仍是 mock 和骨架测试使用的通用进程内入口。
`run_stdio_with_host(backend, host)` 和 `run_with_host(reader, writer, backend, host)`
加入真实项目集成；`run_stdio_native`、`run_stdio_native_default` 和
`run_stdio_host_only` 是上文所述的生产选择器。

## 测试

```bash
cargo fmt -p wxml-lsp -- --check
cargo clippy -p wxml-lsp --all-targets -- -D warnings
cargo test -p wxml-lsp
RUSTDOCFLAGS="-D warnings" cargo doc -p wxml-lsp --no-deps
```

`cargo test -p wxml-lsp` 无需已安装的布局即可运行；`tests/native_lsp_document_symbols.rs`
和后端的 `crates/wxml-backend-tsrs/tests/real_engine.rs` 中的真实类型测试，除非提供
`TSRS_TYPINGS_ROOT` 否则跳过，而 `WXML_REQUIRE_REAL_ENGINE=1` 会把缺失的 typings 门禁
变为失败，而不是绿色的跳过。

原有的 `scripts/native-gates.sh` 40/40 门禁以及 Q2/性能/stdio 套件已由 ADR-0009 移除；
其历史版本可在 tag `pre-slim-20261120` 获取。当前默认 CI 只运行常规的 `check` 任务。

## 限制

- 请求由单个后端 worker 处理；慢查询会使 hover/diagnostics 串行化。该 worker 不可抢占，
  `shutdown` 在两秒后分离。
- `HostOnly` 没有类型查询；类型会话需要固定版本的 typings 布局。仅支持 Linux x86-64
  及 POSIX 绝对根路径。
- 类型引擎在进程内运行：单个请求的 panic 会作为该请求的失败返回，并使会话中毒；OOM、
  abort 或栈溢出会终止整个进程。正在运行的类型工作无法取消。已死亡的会话可为当前请求
  重建一次；若再次失败，该请求丢失且会话被丢弃，之后的请求可再次重建。
- Definition 仅限于 native 引用符号路径能够解码并映射回原文的表达式成员目标。
- 模板主体不会按每个调用实例做完整类型检查；WXS 是静态子集，绝不会被执行。
- 单个 LSP 工作区配合显式的多个 app：不支持多根工作区、不支持根热重载、没有跨 app
  依赖图。
- 快照解析和静态索引受以下预算限制：语法节点/token/深度（`ParseResult::truncated`）、
  源码/样式/资源，以及静态导入/视图（`MAX_STATIC_FILES = 32`、
  `MAX_PROJECT_VIEWS = 512`）；被截断的结果会 fail-closed，或呈现 `incomplete`/
  `isIncomplete`，而不是伪造完整性。

## 安全说明

- typings 发现路径固定到正在运行的可执行文件所在的包；`PATH`、cwd 和环境变量都无法
  重定向它，`TSRS_BIN`/`TSRS_ASSET_ROOT` 不被识别。
- 会话创建之前，typings 会对照 crate 固定值和 `assets.lock.json` 重新校验；symlink、
  硬链接、非常规文件和平台不匹配均 fail-closed。TypeScript 标准库是内嵌的，因此不会
  下载或校验任何引擎产物。
- 进程内会话通过只读虚拟文件系统读取，绝不回退到宿主机；请求/AST/文档符号预算仍然
  限制大小，截断会报告为 `Partial`，绝不会报告为受支持的空结果。
- 绝对路径或包含 `..` 的 `tsconfig` `baseUrl` 值会被丢弃（报告为部分编译选项），因此
  无法逃出项目。
- 后端提供的能力原因和诊断，会在协议边缘按控制/格式字符和长度过滤；native 错误在记录
  日志前不含路径。
