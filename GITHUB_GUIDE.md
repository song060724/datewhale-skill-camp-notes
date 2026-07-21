# GitHub 上传指南

## 前置准备

1. 注册 GitHub 账号：https://github.com
2. 安装 Git：https://git-scm.com/downloads
3. 配置 Git 用户名和邮箱：

```bash
git config --global user.name "你的用户名"
git config --global user.email "你的邮箱"
```

## 快速上传步骤

### 第一步：在 GitHub 创建仓库

1. 登录 GitHub，点击右上角 "+" → "New repository"
2. 仓库名建议：`datewhale-skill-camp-notes`
3. 选择 Public（公开）或 Private（私有）
4. **不要**勾选 "Initialize this repository with a README"
5. 点击 "Create repository"

### 第二步：初始化本地仓库并推送

打开命令行（PowerShell 或 CMD），执行：

```bash
# 进入笔记目录
cd C:\Users\15101\Desktop\datewhale夏令营\notes

# 初始化 Git 仓库
git init

# 添加所有文件
git add .

# 提交
git commit -m "Initial commit: DataWhale Skill 夏令营学习笔记"

# 关联远程仓库（替换为你的 GitHub 仓库地址）
git remote add origin https://github.com/你的用户名/datewhale-skill-camp-notes.git

# 推送到 GitHub
git branch -M main
git push -u origin main
```

### 第三步：后续更新笔记

```bash
# 查看修改状态
git status

# 添加修改的文件
git add .

# 提交修改
git commit -m "更新 Day3 笔记，补充踩坑记录"

# 推送到 GitHub
git push
```

## 常用 Git 命令

| 命令 | 作用 |
|------|------|
| `git status` | 查看当前修改状态 |
| `git add 文件名` | 添加指定文件到暂存区 |
| `git add .` | 添加所有修改的文件 |
| `git commit -m "说明"` | 提交修改并写说明 |
| `git push` | 推送到远程仓库 |
| `git pull` | 拉取远程更新 |
| `git log` | 查看提交历史 |
| `git diff` | 查看具体修改内容 |

## 写好 Git Commit 的建议

- 使用动词开头：添加、更新、修复、重构等
- 简洁明了，说明做了什么
- 示例：
  - `添加 Day5 行业 Skill 笔记`
  - `修复 Day3 代码示例中的错误`
  - `更新 README，补充目录导航`

## 学习笔记维护建议

1. **每天学习后及时更新**：趁热打铁，记忆最清晰
2. **结构化记录**：知识点 + 实战 + 踩坑 + 心得
3. **定期回顾整理**：每周复盘，把零散知识系统化
4. **善用链接**：相关笔记互相引用，形成知识网络
5. **配图辅助**：复杂概念配流程图或截图，更易理解

---

有问题随时查阅 GitHub 官方文档：https://docs.github.com
