---
name: github-pr
description: Create GitHub repositories and manage pull requests
---

# GitHub PR Workflow

Learn how to create repositories and submit pull requests.

## 关键命令

### 创建仓库
```bash
# 初始化新仓库
git init
git add .
git commit -m "Initial commit"

# 在 GitHub 创建仓库
gh repo create my-repo --public --source=. --push

# 或者先创建再关联
gh repo create my-repo --public
git remote add origin https://github.com/username/my-repo.git
git push -u origin main
```

### 提 PR
```bash
# 创建分支
git checkout -b feature/my-feature

# 提交更改
git add .
git commit -m "Add feature"

# 推送到远程
git push -u origin feature/my-feature

# 创建 PR
gh pr create --title "Add feature" --body "Description"

# 或者用 UI
gh pr create --fill  # 自动填充标题和描述
```

### 常用 gh 命令
```bash
gh repo list              # 列出仓库
gh repo view              # 查看当前仓库
gh pr list                # 列出 PR
gh pr status              # PR 状态
gh pr checkout 123        # 检出 PR
gh issue list             # 列出 Issues
```

## Marrow 工作流

1. 修改代码
2. `git status` 查看变更
3. `git diff` 确认修改
4. `git add .` 暂存
5. `git commit -m "message"` 提交
6. `git push` 推送
7. `gh pr create --fill` 创建 PR
