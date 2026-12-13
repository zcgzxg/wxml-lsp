# wxml-project

## Overview
小程序项目模型 crate：`app.json`/`tsconfig.json` 发现、沙箱化的路径/URI/overlay I/O、脚本/WXS/`.d.ts` 元数据提取、资源解析与样式索引。

## Subdirectories & Boundaries
- `src`: [./src/README.md](./src/README.md) - 项目发现、`ProjectPath`/`Overlay`、`TsConfig`、`SourceSet`、`ScriptStyleHints`、`ComponentTypingFacts`、`StyleIndex`，以及 `./src/styles/README.md` 样式表解析器
