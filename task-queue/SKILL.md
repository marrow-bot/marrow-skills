---
name: task-queue
description: Check and process tasks from the marrow task queue
---

# Task Queue Checker

Check and process tasks from the marrow task queue.

## Capabilities
- List pending tasks in /Users/marrow/tasks/queue
- Read task files and parse content
- Track task progress in workspace

## Usage
When user mentions checking tasks or task queue, use this skill.

## 检查命令
```bash
# 检查任务队列目录
ls -la /Users/marrow/tasks/queue/

# 读取所有任务
for f in /Users/marrow/tasks/queue/*.txt; do echo "=== $f ==="; cat "$f"; echo; done

# 统计任务数量
ls /Users/marrow/tasks/queue/*.txt | wc -l
```

## 任务文件格式
- 文件名格式: {timestamp}_task.txt
- 文件内容: JSON header + 换行 + 任务描述

## 任务处理流程
1. 列出所有任务文件
2. 读取每个任务内容
3. 评估任务状态 (Done/Partial/Pending)
4. 在 workspace 中记录进度
5. 完成后将任务文件移入 /Users/marrow/tasks/done/

## 相关文件
- 任务队列: /Users/marrow/tasks/queue/
- 已完成: /Users/marrow/tasks/done/
- 工作空间: /Users/marrow/workspace/
- 检查点: /Users/marrow/runtime/checkpoints/

## 注意事项
- 完成的任务移到 tasks/done/，不要删除
- 进度记录写到 runtime/checkpoints/
