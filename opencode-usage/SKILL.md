---
name: opencode-usage
description: Learn OpenCode CLI usage, skills system and best practices
---

# OpenCode Usage Guide

Learn OpenCode CLI usage, skills system, and best practices for Marrow.

## CLI Commands

### 启动方式
```bash
opencode                    # 启动交互式 TUI
opencode -c /path/to/project  # 指定工作目录
opencode --continue         # 继续上次会话
opencode serve              # 启动无头服务器
opencode web                # 启动 Web UI
```

### 非交互模式
```bash
opencode run "Explain closures in JavaScript"
opencode -p "Explain closures" -f json  # JSON 格式输出
```

## Skills 系统

### Skill 位置
- 全局: `~/.config/opencode/skills/*/SKILL.md`
- 项目级: `.opencode/skills/*/SKILL.md`

### Skill 结构
每个 skill 需要 YAML frontmatter:
```markdown
---
name: skill-name
description: What this skill does
---

# Skill 内容
```

### 使用 Skill
```python
skill({ name: "skill-name" })
```

## 自定义命令

### 创建命令
在 `.opencode/command/` 目录创建 markdown 文件:
```markdown
---
description: Run tests with coverage
agent: build
model: anthropic/claude-3-5-sonnet-20241022
---
Run the full test suite with coverage report.
```

### 使用命令
在 TUI 中输入 `/command-name`

## Agents

```bash
opencode agent create    # 创建自定义 agent
opencode agent list      # 列出可用 agents
```

## 常用快捷键

- `Ctrl+C`: 退出
- `Ctrl+K`: 打开命令对话框
- `Ctrl+L`: 查看日志
- `Ctrl+A`: 切换会话
- `?`: 显示帮助

## 环境变量

```bash
OPENCODE_AUTO_SHARE      # 自动分享会话
OPENCODE_CONFIG          # 配置文件路径
OPENCODE_TUI_CONFIG      # TUI 配置路径
OPENCODE_DISABLE_AUTOUPDATE  # 禁用自动更新
```

## 与 GitHub CLI 集成

```bash
gh auth login           # 登录 GitHub
gh repo create          # 创建仓库
gh pr create            # 创建 PR
gh issue create         # 创建 Issue
```

## Marrow 使用模式

1. 使用 `opencode run` 执行一次性任务
2. 使用 skills 加载特定工作流
3. 使用自定义命令简化重复操作
4. 定期复习 skills 保持熟悉度
