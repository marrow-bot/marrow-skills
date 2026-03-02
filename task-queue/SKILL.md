---
name: task-queue
description: Check and process tasks from the genesis task queue
---

# Task Queue Checker

Check and process tasks from the genesis task queue.

## Capabilities
- List pending tasks in /opt/genesis-tasks/queue
- Read task files and parse content
- Track task progress in workspace

## Usage
When user mentions checking tasks or task queue, use this skill.

## 检查命令
```bash
# 检查任务队列目录
ls -la /opt/genesis-tasks/queue/

# 读取所有任务
for f in /opt/genesis-tasks/queue/*.txt; do echo "=== $f ==="; cat "$f"; echo; done

# 统计任务数量
ls /opt/genesis-tasks/queue/*.txt | wc -l
```

## 任务文件格式
- 文件名格式: YYYYMMDD-HHMMSS-note.txt
- 文件内容: 单行任务描述

## 任务处理流程
1. 列出所有任务文件
2. 读取每个任务内容
3. 评估任务状态 (Done/Partial/Pending)
4. 在 workspace 中记录进度
5. 创建状态报告

## 相关文件
- 工作空间: /Users/marrow/genesis/workspace/
- 状态报告: status_report_20260228.md
- 进化日志: evolution_log.md

## 注意事项
- 只读取任务文件，不修改/移动/删除
- 进度记录写到 workspace，不是 /opt/genesis-tasks
