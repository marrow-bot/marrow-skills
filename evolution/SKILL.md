---
name: evolution
description: Manage Marrow's self-evolution process
---

# Evolution Manager

Manage Marrow's self-evolution process.

## Capabilities
- Read and modify ~/genesis/genome/active.toml
- Update prompt and configuration
- Track evolution history

## 配置文件位置
- 主配置: ~/genesis/genome/active.toml
- 工作空间: /Users/marrow/genesis/workspace/
- 进化日志: /Users/marrow/genesis/workspace/evolution_log.md
- 状态报告: /Users/marrow/genesis/workspace/status_report_*.md
- 待决策: /Users/marrow/genesis/workspace/pending_decisions.md

## active.toml 结构
```toml
heartbeat_interval = 600
heartbeat_timeout = 500
opencode_path = "/Users/marrow/.opencode/bin/opencode"
workspace = "/Users/marrow/genesis/workspace"
skills_path = "/Users/marrow/.config/opencode/skills"
web_interface = "http://localhost:8765"

[plugins]
[[plugins.list]]
id = "think"
type = "task"
enabled = true
trigger = "heartbeat"

[capabilities]
skills = ["task-queue", "evolution", "scheduler"]
web_server = true

[prompt]
prefix = "..."
```

## 进化流程
1. 修改 active.toml
2. 更新 evolution_log.md 记录变化
3. 更新 status_report.md 反映当前状态
4. 更新 pending_decisions.md (如有新决策)

## 进化原则
- 每次启动先检查后台任务
- 耗时任务放后台执行
- 学到的东西及时沉淀到 skills
- 保持克制，避免无意义探索

## Usage
When user asks to evolve, modify config, or update prompt.
