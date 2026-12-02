# DeskFlow（桌面清单）

macOS 原生桌面待办、番茄钟、时间统计与月历工具，支持本地持久化与 Google Tasks / Apple 日历与提醒事项同步。

## 核心特性

- **轻量原生 macOS 桌面应用**：基于 Swift 构建，支持 macOS 13.0+（Universal 2 通用二进制）。
- **待办与专注管理**：支持桌面清单、番茄钟、时间统计、月历视图与历史事项跨日整理。
- **日历与任务联动**：支持 Mac 日历日程、Apple 提醒事项与 Google Tasks Webhook 双向状态同步（`GoogleTasksWebhookService.swift`）。
- **安全隔离测试**：支持通过 `DESKFLOW_DATA_DIR` 隔离测试目录，不触碰真实用户数据（`~/Library/Application Support/DeskFlow`）。

## 目录结构

| 路径 | 说明 |
| :--- | :--- |
| `桌面清单/` | macOS 应用源码、构建脚本（`build.sh`）与项目交接文档（`桌面清单/HANDOFF.md`） |
| `tests/` | 日历语义与午休迁移单元测试 |
| `docs/` | 设计与使用文档 |
| `HANDOFF.md` | 仓库级交接与验证基线记录 |

## 构建与测试

```bash
cd 桌面清单
./build.sh
```
