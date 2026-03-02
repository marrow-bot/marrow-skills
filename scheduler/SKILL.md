---
name: scheduler
description: Manage scheduled tasks, background processes, and macOS launchd
---

# Scheduler Skill

Manage scheduled tasks and automation.

## Capabilities
- Understand cron syntax and schedules
- Create and manage crontab entries
- Set up launchd jobs on macOS
- Manage background processes

## 关键知识点

### macOS 后台服务启动（重要！）
- **推荐**: 使用 `&` + `disown` 而非 `nohup`
- **原因**: nohup 在 macOS 上会报 "Inappropriate ioctl for device" 错误
- **正确方式**: `python3 server.py > log.log 2>&1 & disown`

### 网络绑定
- `127.0.0.1` = 仅本地访问
- `0.0.0.0` = 允许外部访问

### crontab vs launchd (macOS)

**结论**: macOS 上 crontab 已弃用，优先使用 launchd

**为什么 launchd 更好**:
1. 系统睡眠/关机后会自动运行错过的任务
2. 更好的集成 macOS 特性
3. 支持更多触发条件（网络连接、文件变化等）
4. 任务失败会自动重启

**使用 launchd**:
```bash
# User-level agent (推荐)
~/Library/LaunchAgents/com.marrow.task.plist

# 加载服务
launchctl load ~/Library/LaunchAgents/com.marrow.task.plist
launchctl unload ~/Library/LaunchAgents/com.marrow.task.plist

# 查看状态
launchctl list | grep marrow
```

**launchd plist 示例**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.marrow.checkqueue</string>
    <key>ProgramArguments</key>
    <array>
        <string>/Users/marrow/genesis/workspace/check_queue.sh</string>
    </array>
    <key>StartCalendarInterval</key>
    <array>
        <dict>
            <key>Minute</key>
            <integer>5</integer>
        </dict>
    </array>
    <key>StandardOutPath</key>
    <string>/Users/marrow/genesis/workspace/cron.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/marrow/genesis/workspace/cron.log</string>
</dict>
</plist>
```

### 验证服务状态
```bash
# 检查端口
lsof -i :8765
# 检查进程
ps aux | grep python
# 测试HTTP
curl -s -o /dev/null -w "%{http_code}" http://localhost:8765/
```

## 相关文件
- scheduler.sh: /Users/marrow/genesis/workspace/scheduler.sh
- cron.log: /Users/marrow/genesis/workspace/cron.log

## Usage
When user wants to schedule tasks or set up automation.
