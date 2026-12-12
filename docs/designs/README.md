# 设计文档工作区（EGM Designs）

本目录用于存放 Elephant-Goldfish Model（EGM）工作流产出的设计文档，包含仍在评审或实施中的活跃设计，以及已实施或已废弃的历史设计记录。

- 设计索引表见 [./SITEMAP.md](./SITEMAP.md)（保持 `egm-draft` 原生 5 列 `Link | Date | Author | Components | Description`，不额外增加 `Status` 列）。
- 每篇设计文档的生命周期状态仅维护在文档头部的 `* **状态**` 字段，合法取值为：`Proposed | Approved | Implemented | Superseded | Abandoned`。
- 本目录处于仓库文档权威顺序的第 5 级（最低权威级）：
  - 编写或评审设计文档前，请先阅读 [ADR 索引](../adr/README.md) 与 [项目 README 文档导航](../../README.md#文档)（可离线直达全部 5 份 `docs/reference/*.md` 与 `tests/fixtures/README.md`）。
  - 完整权威顺序、手写混合 README 保护名单与目录维护边界见 [AGENTS 约定](../../AGENTS.md#read-first)。
- **交付后回写规范**：设计实施落地或废弃后，仅更新文档头部的 `* **状态**`，并将跨模块架构决策新增至 `docs/adr/`、全局契约/规则并入 `docs/reference/`、模块契约在代码落地后通过 `egm-bootstrap` 同步至纯 EGM 目录 `README.md`。已实施或废弃设计文档保留作历史记录，其实施步骤不再作为现行事实来源。
