# wxml-project/src

## Overview
小程序项目发现、路径/URI 沙箱化、内存 overlay 管理、`tsconfig.json` 加载、源文件收集、脚本属性/提示提取、`.d.ts` 组件类型、资源解析，以及样式索引（`./styles/README.md`）。

## Interface
- `pub mod config`, `discovery`, `files`, `overlay`, `resources`, `script`, `sources`, `styles`, `typing`, `typing_contract`, `typings` [lib.rs:pub_mods]
- `Project`, `ProjectSnapshot`, `ProjectError` (`open`, `open_with_app_json`, `open_with_config`, `open_with_config_scoped`, `open_uri`, `set_overlay`, `remove_overlay`, `read`, `read_optional`, `rediscover`, `refresh_component_properties`, `snapshot`) [lib.rs:Project, lib.rs:ProjectSnapshot]
- `ProjectPath`, `FileKey`, `PathError`, `UriError`, `FileError`, `MAX_FILE_BYTES` (16 MiB), `project_path_from_uri`, `root_path_from_uri`, `uri_for_project_path`, `read_file`, `is_file`, `is_dir`, `absolute_path` [files.rs:ProjectPath, files.rs:read_file]
- `Overlay`, `OverlayError` (`set`, `remove`, `text`, `revision`, `read_text`) [overlay.rs:Overlay]
- `TsConfig`, `ConfigError`, `load_ts_config` (`MAX_EXTENDS_DEPTH = 8`, `MAX_CONFIG_LOADS = 64`, `MAX_CONFIG_BYTES = 8 MiB`, `MAX_MERGED_OPTION_BYTES = 2 MiB`) [config.rs:load_ts_config]
- `discover`, `parse_app_config`, `parse_page_config`, `AppConfig`, `PageConfig`, `Page`, `Component`, `UsingComponent`, `Discovery`, `DiscoveryIssue`, `DiscoveryError` [discovery.rs:discover]
- `Project::collect_sources`, `SourceSet`, `SourceFile`, `SourceKind`, `SourceLimits`, `SourceIssue`, `EXCLUDED_DIRECTORIES` [sources.rs:Project::collect_sources]
- `resolve_script`, `registration_style_hints`, `extract_data_roots`, `extract_component_properties`, `extract_component_property_facts`, `merge_declared_properties`, `DataRoot`, `ComponentPropertyFacts`, `ScriptStyleHints` [script.rs:extract_data_roots]
- `parse_component_typing_facts`, `ComponentTypingFacts`, `TypingComponent`, `TypingProperty`, `TypingEvent`, `TypeText`, `PrimitiveType`, `canonical_component_name`, `component_name_eq` [typing.rs:parse_component_typing_facts]
- `expected_signature`, `DECLARATION_FILE_NAME`, `declaration_path`, `resolve_declaration`, `DeclarationSource`, `DeclarationIssue` [typing_contract.rs:expected_signature, typings.rs:resolve_declaration]
- `resolve_resource`, `resource_candidates`, `ResourceResolution`, `ResourceCandidates` (`MAX_RESOURCE_CANDIDATES = 256`, `MAX_RESOURCE_SCAN_ENTRIES = 4096`) [resources.rs:Project::resolve_resource]
- `StyleIndex`, `StyleViewFacts`, `StyleSheet`, `StyleConfig`, `StyleScope`, `StyleIsolation`, `StyleDiagnosticsPolicy`, `parse_style_sheet` [styles.rs:StyleIndex]
- 子目录：`./styles/README.md`（WXSS/CSS/SCSS 扫描器与解析器）

## Invariants
- `ProjectPath` 非空，将 `'\\'` 规范化为 `'/'`，去掉 `'./'`，并拒绝 NUL、控制/双向/零宽格式字符、绝对路径/盘符路径，以及 `'.'`/`'..'`/`''` 路径分量；`read_file` 与 `project_path_from_uri` 通过 `std::fs::canonicalize` 拒绝逃出 `root` 的 symlink，并将读取上限设为 `MAX_FILE_BYTES` (16 MiB) [files.rs:ProjectPath::new, files.rs:read_file, files.rs:project_path_from_uri]。
- `Overlay::set` 拒绝 `text > MAX_FILE_BYTES` 以及 `revision <= entry.revision`；`Overlay::read_text` 始终优先使用内存 overlay 文本而非磁盘 [overlay.rs:Overlay::set, overlay.rs:Overlay::read_text]。
- `load_ts_config` 的记忆化/访问状态按调用隔离，强制执行 extends 深度/数量/字节预算，并将 `baseUrl`/`paths`/`typeRoots` 重写为相对项目根的路径 [config.rs:Loader, config.rs:rewrite_compiler_options, config.rs:rewrite_type_roots]。
- `discover` 限制 JSON/脚本字节数与组件数量（`MAX_COMPONENTS = 20_000`、`MAX_ISSUES = 1_000`），在 `PageConfig` 中以局部条目遮蔽全局 `usingComponents`，并解析 `plugin://`、本地与 `miniprogram_npm` 包组件 [discovery.rs:discover_with_limits, discovery.rs:PageConfig::get, discovery.rs:classify_component]。
- `collect_sources` 跳过 `EXCLUDED_DIRECTORIES` 与 symlink，将条目数上限设为 `MAX_SCANNED_ENTRIES` (100,000)，并且从不将 WXML 模板接受为项目 overlay [sources.rs:collect_candidates_with_limit, sources.rs:Project::accepts_overlay]。
- `resolve_script` 优先选择 `.ts` 而非 `.js`（两者都存在时设置 `conflict = true`）；仅当 `declared.complete` 为 true 时，`merge_declared_properties` 才用 `PropertySource::Typing` 替换脚本属性 [script.rs:resolve_script, script.rs:merge_declared_properties]。
- `parse_component_typing_facts` 按 `ProjectPath` 排序处理 `SourceKind::Dts`，先出现的 tag 优先；`TypeText::parse` 要求完整消费输入 [typing.rs:parse_component_typing_facts, typing.rs:TypeText::parse]。
- 当将超出 `MAX_CACHED_SHEETS` 或 `MAX_CACHED_STYLE_BYTES` 时，`StyleIndex::sheet` 清空缓存；`!facts.complete` 时 `StyleDiagnosticsPolicy::undefined_classes` 返回空 [styles.rs:StyleIndex::sheet, styles.rs:StyleDiagnosticsPolicy::undefined_classes]。

## Side Effects
- 在项目打开、发现、源文件收集、资源解析与样式索引期间执行只读文件系统操作（`std::fs::canonicalize`、`metadata`、`read_dir`、`File::open`、`read_to_end`） [lib.rs:Project::open_with_config_scoped, files.rs:read_file, sources.rs:collect_candidates_with_limit, resources.rs:ProjectSnapshot::resource_candidates, styles.rs:StyleIndex::parse]。
- 修改内存中的 `Project` 状态（经 `Arc::make_mut` 的 `overlay`、`discovery`、`tsconfig`、`typing`）以及 `StyleIndex` 缓存（`sheets`、`cached_bytes`） [lib.rs:Project::set_overlay, lib.rs:Project::rediscover, styles.rs:StyleIndex::sheet]。

## Verification
- Run: `cargo test -p wxml-project`
