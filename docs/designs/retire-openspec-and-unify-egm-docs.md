# 下线 OpenSpec 并将项目文档统一接入 EGM 体系

*   **作者**：tn_zhuxg
*   **状态**：Implemented
*   **日期**：2026-12-12

--------------------------------------------------------------------------------

## 概述（Overview）

本设计用于下线 `wxml-lsp` 中已停用的 `openspec/` 目录与独立文档总索引 `docs/README.md`，将仓库文档调整为以 Elephant-Goldfish Model（EGM）工作流（`egm-bootstrap`、`egm-brainstorm`、`egm-draft`、`egm-review`）为核心、同时保留架构决策（`docs/adr/`）与跨 crate 规范契约（`docs/reference/`）的结构。调整后，仓库级规则与五级权威顺序统一归入 `AGENTS.md`，完整文档角色说明与阅读顺序迁入根 `README.md`，新特性设计集中于 `docs/designs/`，各代码子目录契约继续由目录 `README.md` 承担。

## 问题定义（The Problem）

当前仓库存在三处文档维护与发现断点：

1.  **已停用的 OpenSpec 残留造成规则来源分歧**：维护者已停止使用 `openspec/`，但其中的能力规格、归档变更与未归档变更 `2026-11-21-trim-unreachable-limits` 仍留在代码库中，且 `AGENTS.md`、`README.md`、`docs/adr/` 与 `docs/reference/` 仍引用这些路径。
2.  **EGM 设计入口缺失且混合文档边界未界定**：`crates/`、`editors/`、`scripts/` 下的纯 EGM 子目录契约/索引已生成，但 `docs/designs/`（`SITEMAP.md` 与 `README.md`）尚未建立；同时，仓库中存在包含手写运维章节与 EGM 索引块的混合 `README.md`（根 `README.md`、`editors/zed/README.md`、`crates/wxml-lsp/README.md`），缺少防误覆盖边界，且 `crates/wxml-lsp/README.md` 的 `Limits` 章节仍将 WXML 解析误称为增量解析并残留已删的 WXS 单文件截断描述。
3.  **`docs/README.md` 与 `AGENTS.md` 入口重叠且缺少 `docs/designs/` 约束**：`AGENTS.md` 与 `docs/README.md` 同时承担文档导航；若新增 `docs/designs/` 而不明确其权威等级与落地回写规则，已实施的设计稿会在代码演进后误导读者；若直接删除 `docs/README.md` 而未迁出其中参考文档角色分工、阅读顺序与维护规则，又会丢失跨模块文档边界。

## 目标（Goals）

*   删除 `openspec/`，并通过绑定主干删除前父提交并推送远端的 git tag（`pre-egm-docs-20261212`）保留只读历史快照（浅克隆需显式拉取 tag）。
*   删除 `docs/README.md`：在 `AGENTS.md` 以精简英文确立五级权威顺序与目录边界（控制常驻上下文体积），并将原 `docs/README.md` 的文档角色分工与阅读顺序迁入根 `README.md`、剩余维护规则并入 `AGENTS.md` 与 `README.md`。
*   清理全仓所有指向 `openspec/`、已删除 `.opencode/skills/` 与 `docs/README.md` 的断链及旧指引。
*   建立 `docs/designs/README.md`（中文基线引导）与 `docs/designs/SITEMAP.md`（`egm-draft` 原生 5 列纯索引表）。
*   明确划分“手写混合 README”（`README.md`、`editors/zed/README.md`、`crates/wxml-lsp/README.md`）与“纯 EGM 契约/索引 README”的维护边界，并手工校准 `crates/wxml-lsp/README.md` 的解析与预算截断描述。

## 非目标（Non-Goals）

*   不将 `docs/adr/`（0001–0013）或 `docs/reference/`（5 份跨 crate 契约与基线）改写为 `docs/designs/`，也不拆散写入各 crate 的 `README.md`。
*   不对 `openspec/specs/`、`openspec/changes/archive/` 或 `openspec/changes/2026-11-21-trim-unreachable-limits/` 做逐条审计或文本迁移（与之相关的独立基线文案校准另案对照源码处理）。
*   不对含有人工正文的手写混合 README 执行整文件 `egm-bootstrap` 覆盖，也不在无源码改动的前提下对已有纯 EGM 子目录重复运行全仓 `egm-bootstrap`。
*   不为 `2026-11-21-trim-unreachable-limits` 新增 ADR，也不修改任何 Rust 源码或测试文件。

--------------------------------------------------------------------------------

## 技术方案（Technical Plan）

### 1. 文档拓扑、角色迁移与五级权威顺序

本次重组后，仓库形成“入口引导 + 五级文档层次”的文档结构，`AGENTS.md` 保持精简英文约定与裁决顺序，详细文档目录与阅读引导置于根 `README.md`：

```text
入口引导：AGENTS.md（项目约定 + 五级权威顺序 + 目录边界） & README.md（项目状态 + 完整文档角色表 + 阅读顺序）
  ├── 1. 代码与默认测试（Rust 源码、tests/fixtures/）
  ├── 2. docs/adr/（0001–0013：已接受的架构决策与模块边界；含历史存根 0004）
  ├── 3. docs/reference/ 核心契约与诊断策略（contracts.md、tsrs-native-contract.md、type-diagnostics.md）
  ├── 4. README.md、wxml-language-feature-baseline.md、benchmarks.md、tests/fixtures/README.md 与各目录 README.md
  └── 5. docs/designs/（最低权威级第 5 级的 EGM 设计工作区：README.md + SITEMAP.md）
```

各层职责与迁移边界如下：

*   **`AGENTS.md`（精简英文）**：移除旧指引，仅用精简英文确立五级权威顺序、`docs/designs/` 最低权威定位、落地回写规则、三份手写混合 README 的保护边界，以及合并自原 `docs/README.md` §4 的维护约束（需求变更先改 `README.md` 或功能基线、不重建 C1 类型桥等；避免将冗长中文表格或 EGM 技能内部步骤塞入每次会话都会加载的 `AGENTS.md`）。
*   **根 `README.md`（中文按需导航）**：在文档索引章节承接原 `docs/README.md` §1（覆盖 5 份 `docs/reference/*.md` 与 `tests/fixtures/README.md` 的职责边界）与 §2（按主题进入 ADR 与参考文档的阅读顺序），保持单一事实归属，同时补充 `docs/designs/` 入口。
*   **`docs/adr/` 与 `docs/reference/`**：沿用 `contracts.md` 与 `tsrs-native-contract.md` 既有分层——核心契约与诊断策略位于第 3 级，功能基线与查询基准位于第 4 级（与项目 `README.md` 同级）。
*   **权威顺序**：`代码与默认测试 > 已接受的 ADR（docs/adr/） > docs/reference/{contracts,tsrs-native-contract,type-diagnostics}.md > 项目 README.md、wxml-language-feature-baseline.md、benchmarks.md、tests/fixtures/README.md 与各目录 README.md > docs/designs/`。

### 2. `docs/designs/` 组织方式与边界隔离

为使 `egm-brainstorm`、`egm-draft`、`egm-review` 既能自动探测目录，又不重演 `docs/adr/0009` 废除 `docs/plans/` 的问题，采取以下约束：

1.  **原生 5 列纯索引表**：`docs/designs/SITEMAP.md` 严格采用 `egm-draft` 原生 5 列表头 `Link | Date | Author | Components | Description`，不自定义 `Status` 列，避免技能追加时破坏列对齐或产生双源状态同步负担；设计文档自身的生命周期状态（`Proposed | Approved | Implemented | Superseded | Abandoned`）仅维护在各文档头部的 `* **状态**` 字段。
2.  **子目录基线引导**：`docs/designs/README.md` 使用中文说明该目录用途，链接索引 `SITEMAP.md` 与基线目录 `../adr/README.md`、`../reference/` 及 `../../AGENTS.md`。
3.  **最低权威与落地回写**：`docs/designs/` 始终处于权威顺序第 5 级。设计实施完成或废弃后，仅更新设计文档头部状态，并将跨模块决策新增为 ADR、全局规则并入 `docs/reference/`、模块契约在代码落地后通过 `egm-bootstrap` 同步进纯 EGM 目录 `README.md`；已实施或废弃设计稿保留作历史设计记录，其实施步骤不再作为现行事实来源。

### 3. `openspec/` 与 `docs/README.md` 下线及断链清理

1.  **历史追溯锚点**：在主干删除提交的父提交创建 git tag `pre-egm-docs-20261212` 并推送至远端仓库，随后整目录删除 `openspec/` 与 `docs/README.md`。
2.  **`openspec/` 引用替换**：检索全仓所有仓库目录，将 `README.md`、`docs/adr/` 与 `docs/reference/` 中的 `openspec/` 路径与流程描述替换为 `docs/designs/` 入口或引用只读历史快照 tag `pre-egm-docs-20261212`（并注明以当前代码与测试为准）。
3.  **`docs/README.md` 断链替换**：`contracts.md` 与 `tsrs-native-contract.md` 已各自内联权威顺序小节，统一改指各自文内权威顺序小节与 `AGENTS.md` / 根 `README.md` 的文档导航；废弃历史存根（`docs/adr/0004`）与 `docs/adr/0005` 同步移除或替换指向 `docs/README.md` 的失效链接。
4.  **`AGENTS.md` 旧指引清理**：移除对 `docs/README.md`、`openspec/`、已不存在的 `.opencode/skills/` 与 `openspec update` 的旧指引。

### 4. README 维护边界划分与过时描述修正

明确划分两类 `README.md` 的更新策略，防止工具覆盖人工运维文档：

*   **手写混合 README（`README.md`、`editors/zed/README.md`、`crates/wxml-lsp/README.md`）**：保留人工运维章节与嵌在其中的 EGM 索引/契约块，禁止对其运行整文件 `egm-bootstrap` 覆盖。本次仅**手工定向修正** `crates/wxml-lsp/README.md` 的 `Limits` 章节：将误写的增量解析表述校准为按快照重新解析并准确反映当前保留的语法解析/源码/样式/资源与静态导入/视图数预算截断（移除已删除的单文件 WXS 截断语义），同时完整保留 `Security notes` 中仍生效的请求/AST/文档符号预算与 `Partial` 截断说明。
*   **纯 EGM 契约/索引 README（`crates/`、`editors/`、`scripts/` 下其余无手写运维章节的目录 README）**：由 `egm-bootstrap` 仅在后续源码或模块边界变更时按需维护，本次无需重跑。

--------------------------------------------------------------------------------

## 已评估的替代方案（Alternatives Considered）

### 方案一：将 `docs/adr/` 和 `docs/reference/` 全部拆散或改写为 EGM 文档

*   **优点**：仓库内形式上只保留目录 `README.md` 与 `docs/designs/`，目录结构最单一。
*   **缺点**：EGM 的目录 `README.md` 只记录当前代码的接口、不变量与副作用，而 `docs/designs/` 面向新增特性设计；两者都无法在不引入重复维护的前提下承载历史决策正文（ADR）和跨 crate 全局契约。
*   **取舍结论**：不采纳。保留 `docs/adr/` 与 `docs/reference/` 可避免破坏全仓现有引用并保留架构决策上下文。

### 方案二：删除 `openspec/` 前先逐条审计 9 份 `specs/` 与未归档变更

*   **优点**：可在删除前逐条核对每份规格中的需求是否已全部进入测试或文档。
*   **缺点**：`openspec/` 已长期停用，逐份核对 9 份 BDD 规格及 `2026-11-21-trim-unreachable-limits` 的审计成本高，且与本仓库以代码、测试和 `docs/reference/` 为主事实来源的规则重复。
*   **取舍结论**：不采纳。直接删除 `openspec/` 并以 git tag `pre-egm-docs-20261212` 保留只读历史快照。

### 方案三：仅删除 `openspec/changes/`，保留或抽检 `openspec/specs/` 中部分核心规格

*   **优点**：折中处理可降低立即丢失未入库边界条件的概率，同时清理掉 14 个归档变更目录。
*   **缺点**：只要 `openspec/specs/` 留在工作树中，仓库就仍存在“OpenSpec vs. `docs/reference/`”两套并行的规格目录，仍无法消除两套规范并存引起的维护与上下文分叉。
*   **取舍结论**：不采纳。整目录退出工作树，仅在后续发现具体行为争议时从 tag `pre-egm-docs-20261212` 查阅并补入测试或规则文档。

### 方案四：保留 `docs/README.md` 作为总入口，并仅将 `docs/designs/` 挂在其下

*   **优点**：无需修改指向 `docs/README.md` 的既有链接。
*   **缺点**：保留 `docs/README.md` 会使仓库同时维持 `AGENTS.md`、`README.md` 和 `docs/README.md` 三处文档入口说明，增加维护与阅读跳转。
*   **取舍结论**：不采纳。将精简权威顺序与边界迁入 `AGENTS.md`、完整文档角色表与阅读顺序迁入根 `README.md` 后删除 `docs/README.md`。

### 方案五：按生命周期状态分级赋予 `docs/designs/` 局部覆盖权（或在 `SITEMAP.md` 维护 `Status` 列）

*   **优点**：索引中直接展示状态，理论上无需打开设计文档即可了解进展。
*   **缺点**：`egm-draft` 默认只写 5 列，追加第 6 列会破坏工具兼容性；且强依赖人工同步状态，一旦状态滞后或代码改动未回写，过期设计会误导开发与评审。
*   **取舍结论**：不采纳。采用 `egm-draft` 原生 5 列索引表并将 `docs/designs/` 固定在第 5 级最低权威，状态仅维护在文档头部，落地后将结论回写到 ADR、`docs/reference/` 或纯 EGM 目录 `README.md`。

### 方案六：对混合 `README.md` 使用 `target_filename="EGM.md"` 或 `.egmignore` 物理隔离

*   **优点**：`egm-bootstrap` 在混合目录写入 `EGM.md` 或跳过忽略目录，可从工具层面避免误覆盖手写 `README.md`。
*   **缺点**：三份混合文档均已将 EGM 索引/契约块直接内嵌于 `README.md` 内部；拆出 `EGM.md` 需迁移并维护两套入口，且 `egm-bootstrap` 本身具备保留手写章节的修正策略。
*   **取舍结论**：暂不拆分 `EGM.md`。在 `AGENTS.md` 中明确列举三份手写混合 README 边界，禁止对其无保护运行整文件覆写，并仅以人工方式维护其手写段落。

--------------------------------------------------------------------------------

## 风险与缓解（Risks & Mitigations）

| 风险项 | 触发条件与影响 | 缓解与回退措施 |
| :--- | :--- | :--- |
| **浅克隆无法检出 `openspec/` 历史** | 浅克隆环境默认不会拉取历史提交与 tag `pre-egm-docs-20261212`，导致本地无法直接检出该 tag 对应的历史快照。 | 将 tag 绑定至主干删除提交的父提交并推送远端；在 `AGENTS.md` 与 `docs/adr/README.md` 中标注只读历史入口为 tag `pre-egm-docs-20261212`（浅克隆需先拉取该 tag 后只读检视，避免写回工作区）。 |
| **未审计直接删除 `openspec/specs/` 导致隐含约束遗漏** | 9 份 spec 中若存在尚未写入单元测试或 `docs/reference/` 的边界条件，删除后在工作树不可见。 | 保留远端只读 tag `pre-egm-docs-20261212`；出现行为争议时从该 tag 检索对应 spec，先补入 `docs/reference/` 或 `docs/adr/`，待代码与 Rust 测试落地后再通过 `egm-bootstrap` 同步至纯 EGM 目录 `README.md`。 |
| **`egm-bootstrap` 误覆盖手写混合 README** | 在根目录、`editors/zed/` 或 `crates/wxml-lsp/` 运行无保护覆写，会丢失手写运维说明。 | 在 `AGENTS.md` 显式列出三份手写混合 README 边界（手写段仅人工编辑），`egm-bootstrap` 仅用于其余纯 EGM 契约/索引 README。 |
| **`docs/designs/` 长期累积过期设计造成认知噪声** | 设计实施后未更新头部状态或未回写 ADR/`docs/reference/`，新接入者误将设计稿当作现行规范。 | 在 `AGENTS.md` 固定 `docs/designs/` 为第 5 级最低权威并声明过期实施步骤不作为事实来源；交付后更新头部状态并完成规范回写。 |

--------------------------------------------------------------------------------

## 详细实施计划（Detailed Implementation Plan）

### 执行顺序与阶段检查点

1.  **Phase 1（主干基线快照，硬性前置）**：确认工作区位于主干基线且无阻塞的未提交更改（若本设计先通过独立 PR/squash 合并，则待合并后在拟执行删除提交的主干父提交上操作）；在该父提交创建 annotated git tag `pre-egm-docs-20261212` 并推送至 `origin`（`git push origin pre-egm-docs-20261212`），验证 `git ls-tree pre-egm-docs-20261212 -- openspec/ docs/README.md` 非空且 `git ls-remote --tags origin pre-egm-docs-20261212` 存在后，方可执行 Phase 2 删除。
2.  **Phase 2（删除、新建与断链清理）**：按下列第 1–14 项执行目录删除、EGM 索引创建与跨文档链接/文案修订（并在落地提交中将本设计文档头部第 4 行 `* **状态**：Proposed` 更新为 `Implemented`）。
3.  **Phase 3（全量验证）**：按 `### 验证计划` 执行残留扫描、历史快照检查、锚点核对与基线检查。

### 文件变更清单

#### 1. `openspec/`（Delete）
*   **类型 / 范围**：废弃目录清理（包含 `config.yaml`、`specs/` 9 个目录、`changes/archive/` 14 个目录及 `changes/2026-11-21-trim-unreachable-limits/`）。
*   **变更内容与原因**：在 Phase 1 完成 tag `pre-egm-docs-20261212` 创建并推送 `origin` 后，整目录删除 `openspec/`，消除并存规格目录带来的分叉。

#### 2. `docs/README.md`（Delete）
*   **类型 / 范围**：独立文档总索引清理。
*   **变更内容与原因**：删除该文件，将其承载的 8 行完整文档角色表（覆盖根 `README.md`、5 份 `docs/reference/*.md`、`tests/fixtures/README.md` 与 `docs/adr/README.md`）和 §2 阅读顺序迁入 `README.md#文档`，将五级权威顺序与 §4 剩余维护规则并入 `AGENTS.md`，避免入口重叠。

#### 3. `docs/designs/README.md`（Create）
*   **类型 / 范围**：EGM 设计工作区说明（中文）。
*   **变更内容与原因**：
    *   说明本目录存放 EGM 设计文档（包含活跃设计以及已实施/已废弃的历史设计记录），引用设计索引 `` `./SITEMAP.md` ``（`SITEMAP.md` 保持原生 5 列，不增加 `Status` 列）。
    *   明示设计文档头部的 `* **状态**` 合法取值为 `Proposed | Approved | Implemented | Superseded | Abandoned`，并说明第 5 级最低权威与交付后回写规范（过期实施步骤不作为现行事实来源）。
    *   提示编写或评审设计文档前先阅读 [../adr/README.md](../adr/README.md) 与 [../../README.md#文档](../../README.md#文档)（可离线直达全部 5 份 `docs/reference/*.md` 与 `tests/fixtures/README.md`，避免指向无索引文件的裸目录 `../reference/`），权威顺序与目录边界指向 [../../AGENTS.md#read-first](../../AGENTS.md#read-first)。

#### 4. `docs/designs/SITEMAP.md`（Create）
*   **类型 / 范围**：EGM 设计文档纯索引表。
*   **变更内容与原因**：
    *   创建不带说明散文的标准 5 列表格（以 `# Design Sitemap` 一级标题与表头 `| Link | Date | Author | Components | Description |` 起始，不自定义 `Status` 列），供 `egm-draft` / `egm-brainstorm` 自动探测并追加新条目。
    *   同步写入本设计的首条索引记录：`| [retire-openspec-and-unify-egm-docs.md](./retire-openspec-and-unify-egm-docs.md) | 2026-12-12 | tn_zhuxg | docs, AGENTS.md, README.md, crates/wxml-lsp/README.md | 下线已停用规格目录与独立文档总索引，将项目文档拓扑统一接入 EGM 体系并校准 wxml-lsp 限制说明 |`。
    *   在实施落地提交中将 `docs/designs/retire-openspec-and-unify-egm-docs.md` 第 4 行更新为 `*   **状态**：Implemented`。

#### 5. `AGENTS.md`（Modify）
*   **类型 / 范围**：仓库级 Agent 规范与总入口（保持英文风格与紧凑体积，替换文本不含小写 `openspec` 或 `.opencode` 子串）。
*   **变更内容与原因**：
    *   **精确移除旧指引**：删除 `## Read first` 下第 10–11 行（`docs/README.md` 权威顺序折行条目）与第 12–18 行（`.opencode/`、旧规格目录、`.opencode/skills/`、`.agents/skills/` 与 `decisions still belong in docs/adr/.` 折行条目）；对 `## Code and docs conventions` 第 157 行仅做行内精确替换，将 `(ADR-0005 and \`docs/README.md\`)` 改为 `(ADR-0005)`（保留第 156、158 行完整句）。
    *   **在 `## Read first`（锚点 `#read-first`）补充精简英文条目**：
        *   五级权威顺序：`code/default tests > accepted ADRs (docs/adr/) > docs/reference/{contracts,tsrs-native-contract,type-diagnostics}.md > README.md, wxml-language-feature-baseline.md, benchmarks.md, tests/fixtures/README.md & directory README.md > docs/designs/`。
        *   完整文档角色表与按主题阅读顺序见 `README.md#文档`。
        *   `docs/designs/` 边界：处于权威顺序第 5 级（最低级），其 `SITEMAP.md` 为纯 5 列索引；功能落地后更新设计文档头部状态，将跨模块决策回写至 `docs/adr/` 或 `docs/reference/`，并在代码/模块边界变更后通过 `egm-bootstrap` 同步纯 EGM 目录 `README.md`。
        *   手写混合 README 保护名单：`README.md`、`editors/zed/README.md`、`crates/wxml-lsp/README.md` 禁止整文件运行 `egm-bootstrap` 覆写。
        *   历史快照入口：已退场的规格与变更归档保留在只读历史 tag `pre-egm-docs-20261212` 中（浅克隆需先拉取该 tag 后只读检视）。
    *   **在 `## Code and docs conventions` 合并迁入 `docs/README.md` §4 未覆盖规则（精简英文）**：
        *   需求变更先更新 `README.md` 或 `docs/reference/wxml-language-feature-baseline.md`；跨模块取舍复制 `docs/adr/template.md` 新增 ADR。
        *   临时实验结论、环境、方法、限制与最小可复查数据写入 ADR、`docs/reference/` 或提交说明，不恢复 `docs/evidence/`。
        *   不重建已删除的 `C1` 类型桥、Node 后端或迁移期过程文档。

#### 6. `README.md`（Modify）
*   **类型 / 范围**：项目根 README（手写混合 README；原样保留第 232–252 行 `## Subdirectories & System Boundaries` 至 `## System Verification` 的全部 EGM 块）。
*   **变更内容与原因**：
    *   更新第 174–176 行仓库结构树：移除 `openspec/` 条目，补入 `docs/designs/`（`# EGM 设计索引（SITEMAP.md）与设计文档`）。
    *   扩展第 224–230 行 `## 文档`（锚点 `#文档`）：
        *   移除第 226 行 `[文档索引](docs/README.md)` 与第 230 行旧变更流程链接，替换并合并第 227–229 行的重复链接，提供指向 `[AGENTS 约定](AGENTS.md#read-first)` 与 `[设计索引](docs/designs/SITEMAP.md)` 的入口。
        *   迁入原 `docs/README.md` §1 完整 8 行文档角色表（覆盖 `README.md`、`wxml-language-feature-baseline.md`、`contracts.md`、`tsrs-native-contract.md`、`type-diagnostics.md`、`benchmarks.md`、`tests/fixtures/README.md` 与 `docs/adr/README.md`），同时将所有相对路径重定基至仓库根（`docs/reference/*.md`、`docs/adr/README.md`、`tests/fixtures/README.md`），表内首行 `[项目 README]` 指向 `#能力摘要`。
        *   迁入原 `docs/README.md` §2 阅读顺序，删除无效自指的第 2 步（“阅读本索引”），合并为第 1 步（“阅读本 README 的能力摘要与上表了解项目范围与文档归属”）并按主题重定基各文档链接。

#### 7. `docs/adr/README.md`（Modify）
*   **类型 / 范围**：ADR 索引与维护约定（替换文本不含小写 `openspec` 子串）。
*   **变更内容与原因**：仅更新第 28 行（ADR-0012）与第 30 行（ADR-0013），将 `openspec/changes/archive/2026-11-21-replace-tsgo-with-tsrs-session/` 与 `openspec/changes/archive/2026-11-22-engine-checked-component-bindings/` 分别替换为“原变更归档 `2026-11-21-replace-tsgo-with-tsrs-session` 保留在只读历史 tag `pre-egm-docs-20261212` 中，当前实现以代码与测试为准”和“原变更归档 `2026-11-22-engine-checked-component-bindings` 保留在只读历史 tag `pre-egm-docs-20261212` 中”。

#### 8. `docs/adr/0004-parallel-delivery-and-validation-gates.md`（Modify）
*   **类型 / 范围**：已废弃历史存根 ADR 的断链清理。
*   **变更内容与原因**：删除第 24 行的 `- [文档索引](../README.md)`（第 11、15、22、23 行已链接至 `../../README.md` 与 `../../AGENTS.md`），避免指向已删除的 `docs/README.md` 且无重复参考项。

#### 9. `docs/adr/0005-self-contained-project-documentation.md`（Modify）
*   **类型 / 范围**：文档自包含规范 ADR 的断链清理。
*   **变更内容与原因**：删除第 79 行的 `- [文档索引](../README.md)`（第 78、82 行已链接至 `[项目 README](../../README.md)` 与 `[项目 AGENTS 约定](../../AGENTS.md)`），保持 ADR-0005 自身无断链且无重复参考条目。

#### 10. `docs/adr/0012-in-process-tsrs-session.md`（Modify）
*   **类型 / 范围**：ADR-0012 元数据与追溯链接修复（替换文本不含小写 `openspec` 子串）。
*   **变更内容与原因**：
    *   第 5 行：移除 `和 openspec 变更记录`，改为 `**Status**: accepted（架构约定；实现与验收进度以代码与测试为准）`。
    *   第 145 行：将 `实现与任务拆分见 \`openspec/changes/archive/2026-11-21-replace-tsgo-with-tsrs-session/\`。` 替换为 `实现与任务拆分原归档（2026-11-21-replace-tsgo-with-tsrs-session）保留在只读历史 tag \`pre-egm-docs-20261212\` 中，当前实现以代码与测试为准。`。

#### 11. `docs/adr/0013-engine-checked-component-bindings.md`（Modify）
*   **类型 / 范围**：ADR-0013 元数据与追溯链接修复（替换文本不含小写 `openspec` 子串）。
*   **变更内容与原因**：
    *   第 5 行：移除 `和 openspec 变更记录`，改为 `**Status**: accepted（架构约定；实现与验收进度以代码与测试为准）`。
    *   第 215 行：将 `任务拆分与规格增量见 [openspec 变更](../../openspec/changes/archive/2026-11-22-engine-checked-component-bindings/proposal.md)。` 替换为 `任务拆分与规格增量原归档（2026-11-22-engine-checked-component-bindings）保留在只读历史 tag \`pre-egm-docs-20261212\` 中，当前实现以代码与测试为准。`。
    *   第 226 行（`## References`）：删除该重复的 `openspec 变更` 失效链接条目（第 215 行已给出 tag 追溯说明）。

#### 12. `docs/reference/contracts.md`（Modify）
*   **类型 / 范围**：基础契约引用修复。
*   **变更内容与原因**：
    *   第 7 行：将 `[文档索引](../README.md#3-权威顺序)` 改为指向本文内联 `[第 1 节](#1-权威顺序)` 与 `[AGENTS 约定](../../AGENTS.md#read-first)`。
    *   第 18 行：将 `追溯方式见[文档索引](../README.md#3-权威顺序)` 改为 `追溯方式见 tag pre-slim-20261120 与 git 历史`。
    *   第 247 行：将 `按[文档索引](../README.md#1-文档角色)的角色归属评审` 改为 `按[项目 README 文档角色表](../../README.md#文档)与[ADR 索引](../adr/README.md)评审`。

#### 13. `docs/reference/tsrs-native-contract.md`（Modify）
*   **类型 / 范围**：原生类型后端合同引用修复（替换文本不含小写 `openspec` 子串）。
*   **变更内容与原因**：更新第 7 行，移除 `../../openspec/changes/archive/2026-11-21-replace-tsgo-with-tsrs-session/` 与 `../README.md#3-权威顺序` 两个断链，替换为 `迁移归档（2026-11-21-replace-tsgo-with-tsrs-session）保留在只读历史 tag \`pre-egm-docs-20261212\` 中，早期历史版本见 tag \`pre-slim-20261120\`。权威顺序见下文[1.2 节](#12-权威顺序)与[AGENTS 约定](../../AGENTS.md#read-first)。`。

#### 14. `crates/wxml-lsp/README.md`（Modify）
*   **类型 / 范围**：手写混合 README 定向修正（禁止运行 `egm-bootstrap`）。
*   **变更内容与原因**：以英文手工改写 `## Limits` 第 147–148 行为以下精确文本，准确反映 `wxml-syntax` 快照解析预算（`ParseResult::truncated`）、`wxml-project` 的 `source`/`style`/`resource` 预算与 `wxml-lsp` 静态导入/视图预算（`MAX_STATIC_FILES = 32`、`MAX_PROJECT_VIEWS = 512`），同时保留 `Security notes` 第 160–161 行 `request/AST/document-symbol` 预算与 `Partial` 截断说明、第 12–15 行子目录索引及全部其余人工章节：
    ```markdown
    - Snapshot parsing and static indexing are bounded by syntax node/token/depth
      (`ParseResult::truncated`), source/style/resource, and static-import/view
      (`MAX_STATIC_FILES = 32`, `MAX_PROJECT_VIEWS = 512`) budgets; truncated
      results fail closed or surface `incomplete`/`isIncomplete` rather than
      fabricated completeness.
    ```

### 验证计划（Verification Plan）

*   **旧路径与残留扫描（拆分避免子目录误报）**：
    *   对全部活跃文档路径（含新建的 `docs/designs/README.md` 与 `docs/designs/SITEMAP.md`，仅排除记录本方案背景的 `docs/designs/retire-openspec-and-unify-egm-docs.md`）执行 `rg -n 'openspec|docs/README\.md|\.opencode|\.agents/skills' AGENTS.md README.md docs/adr/ docs/reference/ docs/designs/README.md docs/designs/SITEMAP.md crates/ editors/ scripts/ tests/`，确认返回空结果（可追加 `-i` 复核无任何小写/大小写变体残留）。
    *   仅对 `docs/adr/` 与 `docs/reference/` 执行 `rg -n -P '(?<!\.\./)\.\./README\.md' docs/adr/ docs/reference/`，确认返回空结果（不扫描 `crates/` 等子目录，避免误匹配合法的父级 `../README.md`）。
*   **删除结果与远端 Tag 快照校验**：确认 `openspec/` 与 `docs/README.md` 已不存在于工作树与 `HEAD`；执行 `git ls-tree pre-egm-docs-20261212 -- openspec/ docs/README.md`（非空）与 `git ls-remote --tags origin pre-egm-docs-20261212`（存在）。
*   **EGM 索引与跨文件链接/锚点有效性检查**：确认 `docs/designs/README.md` 与 `docs/designs/SITEMAP.md` 存在、`SITEMAP.md` 为原生 5 列且已登记本设计、本设计第 4 行状态已更新为 `Implemented`；逐一核验新建与修改文档中所有相对文件路径存在，且 `#read-first`、`#文档`、`#能力摘要`、`#1-权威顺序`、`#12-权威顺序` 在目标文档中均有对应标题。
*   **手写混合 README 保护与基线检查**：通过 `git diff README.md editors/zed/README.md crates/wxml-lsp/README.md` 核对 `README.md` 第 232–252 行、`editors/zed/README.md` 全文及 `crates/wxml-lsp/README.md` 第 12–15、160–161 行与其余人工章节无预期外改动，且第 147–148 行已更新为目标英文文案；执行 `git status` 与 `git diff --check` 确认无多余临时文件与空白格式错误。

--------------------------------------------------------------------------------

*Drafted with EGM*
