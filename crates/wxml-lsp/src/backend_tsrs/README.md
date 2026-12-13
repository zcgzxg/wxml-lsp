# wxml-lsp/src/backend_tsrs

## Overview
`wxml-lsp` 对 `wxml-backend-tsrs` 的适配层：包/typings 发现与环境加载、`RequestPlan` / `ShadowLayout` 构建、契约探针规划，以及为 hover、诊断、定义、补全、文档符号和脚本符号执行 `wxml_types::Backend`。

## Interface
- `pub(crate) mod completion`、`component_bindings`、`component_facts`、`contracts`、`definition`、`diagnostics`、`document_symbol`、`engine`、`environment`、`event_completion`、`hover`、`input`、`mapping`、`query`、`runtime`、`session`、`symbols` [mod.rs:completion..symbols]
- `engine::{DiscoveredInstall, EngineDiscoveryError, discover_from_current_exe}`、`environment::{Environment, EnvironmentLoadError, load_environment, degradation_reason}` [engine.rs:discover_from_current_exe, environment.rs:load_environment]
- `runtime::{VirtualSessionFactory, virtual_cwd}`、`session::{QuerySession, SessionFactory, NativeSessionFactory, HostOnlySessionFactory}` [runtime.rs:VirtualSessionFactory, session.rs:QuerySession]
- `input::{ViewProvider, HostViewProvider, RequestPlan, ScriptRequestPlan, OpenPlan, build_request_plan, build_point_request_plan, build_completion_request_plan}` [input.rs:build_request_plan]
- `mapping::{ShadowLayout, FragmentMap, NativeRange, MappingError}` [mapping.rs:ShadowLayout]
- `contracts::{ContractPlan, plan, needs_methods, has_ts_check}` [contracts.rs:plan]
- `component_facts::{ComponentFactsCache, ComponentUsageFacts, ScriptPropertyFacts, analysis_input}`、`component_bindings::{ComponentBindingDiagnostics, diagnostics}` [component_facts.rs:ComponentFactsCache, component_bindings.rs:diagnostics]
- `hover::hover`、`diagnostics::{diagnostics, script_diagnostics}`、`definition::definition`、`document_symbol::document_symbols`、`symbols::symbols`、`completion::{completion, root_completion, member_root, expression_site}`、`event_completion::{completion, declared_event_items, EventCandidateCache}` [hover.rs:hover, diagnostics.rs:diagnostics, definition.rs:definition, completion.rs:completion, event_completion.rs:completion]
- 子目录：`./environment/README.md`（测试替身、fixture 与 `TSRS_TYPINGS_ROOT` 门控测试）、`./query/README.md`（重新导出的查询 DTO）

## Invariants
- `discover_from_current_exe` 要求存在 `<package_root>/bin/wxml-lsp`，且目录不是 `symlink` 并具有安全的 Unix 权限；`HostOnlySessionFactory::start` 以 `MissingAsset` fail-closed（失败即拒绝） [engine.rs:discover, engine.rs:validate_package_directory, session.rs:HostOnlySessionFactory::start]。
- `RequestIdentity` 和 `ScriptIdentity` 通过 FNV-1a 对排序后的输入文件做指纹，并记录 `TypeEnvironmentIdentity`，因此仅当文件和环境均未变化时才可复用快照；`Environment::Trusted` 在会话启动前校验编译选项 [input.rs:RequestIdentity, input.rs:RequestPlan::input]。
- `ShadowLayout` 从不截断无效或跨边界的原生范围，而是返回 `MappingError::MappingGap` [mapping.rs:ShadowLayout::map_native_range]。
- `diagnostics` 合并宿主语法诊断与原生语义/语法诊断；命中契约时抑制合成噪声 `[6133, 6196, 2353]`；对契约赋值探针 `[2322, 2345, 2739, 2741]` 去重；并排除 `NativeRange::Script` 诊断 [diagnostics.rs:diagnostics]。
- `component_bindings` 将检查的标签数上限设为 `MAX_TAGS`（64），每个标签的诊断数上限设为 `MAX_DIAGNOSTICS_PER_TAG`（8），且从不诊断未证实（`proven == false`）的属性 [component_bindings.rs:Pass::run, component_bindings.rs:LiteralContract::from_property]。
- `event_completion` 和 `symbols` 只对脚本做语法分析，不打开原生会话；`document_symbol` 只查询所属脚本 [event_completion.rs:completion, symbols.rs:symbols, document_symbol.rs:document_symbols]。

## Side Effects
- `engine::discover_from_current_exe` 和 `environment::load_environment` 检查 `current_exe()`、文件系统元数据以及磁盘上固定版本的 `.d.ts` 文件 [engine.rs:discover_from_current_exe, environment.rs:load_environment]。
- `NativeSessionFactory::start` / `VirtualSessionFactory::start` 启动并关闭进程内 `NativeSession` 实例；查询处理器调用 `QuerySession` RPC，`event_completion` 更新 `Mutex<Option<EventCandidateCache>>` [session.rs:NativeSessionFactory::start, event_completion.rs:completion]。

## Verification
- Run: `cargo test -p wxml-lsp`
