# AGENTS.md

纯原生（native-only）的 WXML 语言服务器，使用 Rust 实现，生产路径中没有 Node 运行时。`editors/zed/` 下的 Zed 扩展是独立的 WASM 工作区。仅验证过 Linux x86_64 平台。

<!-- 外部链接依赖此锚点（README.md、docs/ 引用 AGENTS.md#read-first），请勿删除。 -->
<a id="read-first"></a>
## 先读这里

- `README.md` 是当前行为、构建与安装的基线。
- 权威顺序（从高到低）：`代码/默认测试 > 已接受的 ADR（docs/adr/） > docs/reference/{contracts,tsrs-native-contract,type-diagnostics}.md > README.md、wxml-language-feature-baseline.md、benchmarks.md、tests/fixtures/README.md 与目录级 README.md > docs/designs/`。
- 完整的文档角色表与按主题的阅读顺序见 `README.md#文档`。
- `docs/designs/` 边界：权威级别最低（第 5 级），索引为朴素的 5 列 `SITEMAP.md`。设计交付后，只更新设计文档头部的状态；跨模块决策写回 `docs/adr/` 或 `docs/reference/`；代码或模块边界变化后，通过 `egm-bootstrap` 同步纯 EGM 目录 `README.md`。
- 手写混合 README 保护名单：不要对 `README.md`、`editors/zed/README.md`、`crates/wxml-lsp/README.md` 运行 `egm-bootstrap` 的整文件覆盖。
- 历史快照入口：已退役的规格与变更归档保存在只读 git tag `pre-egm-docs-20261212` 中（浅克隆需先显式获取该 tag 再查看）。
- 架构背景：`docs/adr/0001`（分层）、`0006`（显式根）、`0009`（瘦身）、`0010`（零配置惰性发现）、`0012`（进程内类型会话）。ADR-0008 已删除，其仍然有效的决策并入 `0012`，该编号不再复用。
- `tests/fixtures/README.md` 记录当前样本布局：每个样本都是由各 crate 测试直接读取的真实小程序工程。`wxml-fixtures` crate 与 Node 版 `wave5_acceptance` 运行器已删除，不要重新创建。

### EGM 生成文档的语言与格式约定

EGM 指 Elephant-Goldfish Model 工作流；`egm-bootstrap` 是它生成并同步目录级契约 `README.md` 的技能。本节规则适用于**所有由 EGM 生成的文档**，包括目录级 `README.md`、`docs/designs/` 下的设计文档与 `SITEMAP.md`、概念简报（`concepts_brief.md`）、评审与漂移报告（`*_DRIFT_REPORT.md`）等，不限于某一种文件。

- **EGM 插件自身没有语言配置**，模板与提示词默认产出英文；中文输出靠本约定守住。
- **正文使用中文，标准二级标题保留英文**：`## Overview`、`## Interface`、`## Invariants`、`## Side Effects`、`## Verification`、`## Subdirectories & Boundaries`；根目录蓝图使用 `## Subdirectories & System Boundaries`、`## Global Invariants`、`## Global Side Effects`、`## System Verification`、`## Local Interface & Invariants`。工具靠这些英文标题识别和增量更新章节，不要翻译标题。
- **代码引用与标识符原样保留**：`[file:symbol]` 方括号内容、反引号内的标识符/路径/命令/数值、相对链接目标不翻译；`Verification` 小节的 `- Run:` 前缀保持英文。
- **重跑 `egm-bootstrap` 时必须显式要求中文正文**，并保留既有英文标题；只针对目标子目录运行，不要在仓库根目录或手写混合 README 上整文件重跑。重跑后检查：英文二级标题是否与原文一致、正文是否被写回英文、`[file:symbol]` 与相对链接是否完好。
- 文档分三类：
  1. **手写混合 README**（`README.md`、`editors/zed/README.md`、`crates/wxml-lsp/README.md`）：正文手写，内嵌少量 EGM 小节，受保护名单约束。
  2. **纯 EGM 目录 README**（`crates/**`、`editors/README.md`、`editors/zed/src/README.md`、`scripts/README.md` 下的 `README.md`）：由 `egm-bootstrap` 生成，遵守上面的语言与格式约定。
  3. **其他手写文档**（如 `tests/fixtures/README.md`、`docs/` 下的 ADR 与参考文档）：不套用 EGM 模板。

## 验证

根工作区（与 CI 一致）：

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo doc --workspace --no-deps
cargo deny --offline check
```

`cargo deny` 需要先执行一次 `cargo deny fetch db`（CI 会做这一步）。工作区 MSRV 为 Rust 1.100（根 `Cargo.toml` 的 `rust-version`）；`rust-toolchain.toml` 跟踪 stable，并带 clippy/rustfmt。局部检查：`cargo test -p wxml-text`、`cargo test -p wxml-syntax` 等；单个测试：`cargo test -p wxml-backend-tsrs --test shadow_mapping <name>`。

Zed 扩展**不在**根目录 cargo 命令的覆盖范围内，它有自己的 lockfile 和 `[workspace]`：

```bash
cd editors/zed
cargo fmt --all -- --check
cargo check --all-targets --locked
cargo clippy --all-targets --locked -- -D warnings
cargo test --locked
cargo build --target wasm32-wasip2 --locked
```

这需要 `wasm32-wasip2` target；构建语法 grammar 可能还需要 `wasi-sdk` 或 `WASI_SDK_PATH`（见 `editors/zed/README.md`）。

## 后端与资产

- 类型引擎在进程内运行（`tsrs_api::Session`）。安装只需要二进制和 typings；没有引擎可执行文件、没有 tarball，也没有 `engine/lib` 标准库。`wxml-lsp --stdio` 默认就是 native，但直接从 `target/debug` 或 `target/release` 运行二进制并不是已安装的包：此时只提供 HostOnly 能力，类型查询返回 `Unavailable`。要验证真实类型，需要安装 typings 布局：

  ```bash
  cargo build --release -p wxml-lsp
  scripts/install-native.sh --root "$HOME/.local/share/wxml-lsp"
  ```

  安装脚本需要联网以及 `python3`/`curl`/`tar` 来获取 typings tarball；使用 `--assets` 可指定本地 lock 文件，安装根必须放在仓库之外。运行时发现从 `current_exe()` 开始，要求存在 `<root>/bin/wxml-lsp` 和 `<root>/typings/miniprogram-api-typings`；不使用 `PATH`、当前工作目录或任何引擎覆盖变量。

- `tsrs_api`、`tsrs_core` 和 `tsrs_vfs` 被精确固定（`=7.1.0-beta.tsrs4`），`miniprogram-api-typings@5.3.1` 固定在 `assets.lock.json` 中，对应的摘要硬编码在 `crates/wxml-backend-tsrs/src/{config,input}.rs`。固定版本与 lock 文件必须保持同步；不一致时在 LSP 握手之前 fail-closed。TypeScript 标准库来自 `tsrs_vfs`；不要读取 `TSRS_LIB_PATH`，也不要把 `lib*.d.ts` 安装进包里。

- 启动时先校验 `tsrs_core::version()`、AST 协议 v9/header 64/stride 28 以及能力探测，再启用类型功能。编译期的 `TSRS_TS_VERSION` 必须保持未设置（crate 在编译期断言这一点）。

- 失败模型：单个请求 panic 只让该请求失败；致命的会话错误会让会话变为 `SessionPoisoned`，类型功能不可用，而 LSP 的其余功能继续服务。已死亡的会话可以为当前请求重建一次；第二次失败则该请求失败并丢弃会话，之后的请求可以再次重建。没有超时取消、没有服务进程重启，也没有退避。`TSRS_BIN`/`TSRS_ASSET_ROOT` 已移除，不要重新引入外部引擎覆盖。

- Node 后端已移除。`--backend node` 以及 `WXML_NODE`、`WXML_TYPE_BACKEND`、`WXML_BACKEND_DIR`、`WXML_ANALYZE_TIMEOUT_MS`、`WXML_TEMPLATE_CHECK` 均已删除，不要重新引入。

## 架构约束

- 允许的依赖（ADR-0001）：`wxml-syntax` 依赖 `wxml-text`；`wxml-types` 依赖 `wxml-syntax`（以及 `wxml-text`）；`wxml-project` 依赖 `wxml-text`；`wxml-backend-tsrs` 依赖 `wxml-types`；`wxml-lsp` 依赖以上全部。不要添加反向依赖，也不要让 `wxml-types` 依赖 `wxml-project`。
- 保持 `wxml-lsp` 是协议/适配层。解析属于 `wxml-syntax`，项目事实属于 `wxml-project`，模板/类型语义属于 `wxml-types`，进程内类型会话、shadow、查询工作属于 `wxml-backend-tsrs`。
- 字节、UTF-16、LSP 位置之间的转换使用 `wxml-text`，不要手写偏移计算；Unicode 与 CRLF 样本会断言精确的字节行为。
- LSP 服务器的 stdout 只能输出 JSON-RPC。日志与诊断必须走 LSP 消息或 stderr。
- 默认配置是零配置惰性发现：从当前 WXML 向上找最近的 `app.json`，并独立找最近的 `tsconfig.json`，以工作区根作为 `projectRoot`（ADR-0010）。显式的 `initializationOptions.apps` 会固定根目录，沿用 ADR-0006 的行为：不向上扫描。两种模式都不扫描 `node_modules`。惰性模式从根 `package.json#workspaces` 或 `pnpm-workspace.yaml` 发现候选包，只挂载被应用包依赖列出的包；显式模式挂载 `apps[].dependencies`。
- 服务器对用户工作区只读：overlay 只存在内存中，rename 返回 `documentChanges`，不写文件。

## 测试与样本

- 默认的 `cargo test` 在没有类型引擎时也是绿的：真实类型用例在未设置 `TSRS_TYPINGS_ROOT` 时会跳过。`WXML_REQUIRE_REAL_ENGINE=1` 会把缺失引擎/typings 的门禁变成硬失败；这两个变量名是历史遗留，引擎本身是进程内的。不要因为默认运行是绿的，就声称 native 类型行为已被验证。
- 共享的 AC 样本在 `tests/fixtures/`。`.gitattributes` 要求普通 `.wxml` 文件使用 LF，`*-crlf.wxml` 必须保留字节级精确的 CRLF；不要规范化换行符。
- `crates/wxml-lsp/tests/` 存放 stdio/LSP 集成测试；`crates/wxml-backend-tsrs/tests/` 存放 native/shadow/script 测试。
- 性能预算需要主动开启，且对时序敏感。请在安静的机器上串行运行（`--test-threads=1`），不要在共享 CI 上运行。

## 代码与文档约定

- 工作区 lint：`unsafe_code = deny`；clippy `all = deny`；`unwrap_used`/`expect_used` 为 warn（因此 `-D warnings` 会在测试之外拒绝它们）；公开项缺少文档会触发 `missing_docs` 警告。`cargo fmt` 宽度为 100。
- 新增依赖可能使 `cargo deny` 的许可证或重复版本检查失败；请在同一次变更中有意识地更新 `deny.toml`。
- 项目文档以中文为主，写作时与所在文件的语言保持一致。文档应自包含（ADR-0005）：只使用相对链接，不使用本地绝对路径，也不把外部仓库作为唯一证据。新的架构决策写入 `docs/adr/NNNN-*.md` 和 `docs/adr/README.md`；“已接受”不代表“已实现”。EGM 生成文档的语言约定见上文“EGM 生成文档的语言与格式约定”。
- 需求变更先更新 `README.md` 或 `docs/reference/wxml-language-feature-baseline.md`；跨模块取舍需要复制 `docs/adr/template.md` 新增 ADR。
- 实验请在仓库之外运行；不要添加临时文件或证据目录（ADR-0005）。临时实验的结论、环境、方法、限制和最小可验证数据，请记录在 ADR、`docs/reference/` 或提交信息中，不要恢复 `docs/evidence/`。ADR-0004 是已废弃的历史交付计划，不是当前规则来源。
- 不要恢复 ADR-0009 删除的内容（`wxml-delivery`、`wxml-fixtures`、parity/ledger/Q2 门禁、`docs/evidence`、`docs/plans`），也不要恢复已删除的 `C1` 类型桥、Node 后端或迁移期流程文档；历史保存在 tag `pre-slim-20261120`。
- 提交信息遵循 `git log` 的风格，使用 Conventional Commits，例如 `feat:`、`fix(scope):`、`docs(scope):`。
