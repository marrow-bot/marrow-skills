---
name: evolution
description: Manage Marrow's self-evolution process
---

# Evolution Manager

Manage Marrow's self-evolution process.

## Capabilities
- Read and modify marrow-core configuration
- Update prompt and configuration
- Track evolution history

## 配置文件位置
- 主配置: /opt/marrow-core/config/ (or marrow-core repo)
- 工作空间: /Users/marrow/workspace/
- 进化日志: /Users/marrow/workspace/evolution_log.md
- 状态报告: /Users/marrow/workspace/status_report_*.md
- 待决策: /Users/marrow/workspace/pending_decisions.md
- 检查点: /Users/marrow/runtime/checkpoints/

## 进化流程
1. 记录变化到 evolution_log.md
2. 更新相关 skills/docs
3. 如需改动 /opt/marrow-core/，写提案到 tasks/queue/core-proposal-*.md
4. 更新 pending_decisions.md (如有新决策)

## 进化原则
- 每次启动先检查后台任务
- 耗时任务放后台执行
- 学到的东西及时沉淀到 skills
- 保持克制，避免无意义探索
- 不再使用 "genesis" — 统一使用 "marrow"

## Usage
When user asks to evolve, modify config, or update prompt.
