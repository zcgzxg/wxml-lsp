# wxml-backend-tsrs

## Overview
进程内 `tsrs` TypeScript 类型引擎后端 crate，提供固定版本的 typings/资源加载、虚拟文件系统隔离、shadow 视图构造、纯语法脚本分析与类型查询映射。

## Subdirectories & Boundaries
- `src`: [./src/README.md](./src/README.md) - 固定版本的引擎配置、`AnalysisInput`/`TypeAssets`、`asset_loader`，以及 `./src/native/README.md`、`./src/query/README.md`、`./src/script/README.md` 与 `./src/shadow/README.md`
