# crates

## Overview
原生 WXML 语言服务器的工作区 crate，按 ADR-0001 分层：文本坐标（`wxml-text`）、语法/AST（`wxml-syntax`）、共享类型/模板契约（`wxml-types`）、项目发现与样式/脚本索引（`wxml-project`）、进程内 `tsrs` 后端（`wxml-backend-tsrs`），以及 LSP 服务器/处理器（`wxml-lsp`）。

## Subdirectories & Boundaries
- `wxml-text`: [./wxml-text/README.md](./wxml-text/README.md) - UTF-8 字节 / UTF-16 `LineIndex`，以及带类型的 `TextRange` / `SourceRange` / `FragmentRange` 原语
- `wxml-syntax`: [./wxml-syntax/README.md](./wxml-syntax/README.md) - WXML 标记与 mustache 表达式的词法分析器/解析器、带类型的 AST 和 `SourceMap`
- `wxml-types`: [./wxml-types/README.md](./wxml-types/README.md) - `Backend` trait、`CapabilityStatus`、`RequestContext`、`TemplateAnalyzer`、`TemplateSemantics`、`summarize_wxs` 和 `MockBackend`
- `wxml-project`: [./wxml-project/README.md](./wxml-project/README.md) - 沙箱化的 `ProjectPath`/`Overlay`、`app.json`/`tsconfig.json` 发现、`SourceSet`、脚本/typings 提取、资源解析和 `StyleIndex`
- `wxml-backend-tsrs`: [./wxml-backend-tsrs/README.md](./wxml-backend-tsrs/README.md) - 版本锁定的 `tsrs_api::Session` 传输、只读 `VirtualFileSystem`、AST v9 解码器、`shadow` 视图构建器、`script` 分析器和 `query` 映射器
- `wxml-lsp`: [./wxml-lsp/README.md](./wxml-lsp/README.md) - LSP 服务器二进制/库、JSON-RPC 传输、`Scheduler`、`Workspace`、`ProjectState`、处理器、补全和跨文件语义
