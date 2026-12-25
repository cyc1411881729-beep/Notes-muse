# GitHub 使用笔记

> 记录 Git 和 GitHub 的常用操作：建仓库、克隆、提交、推送、拉取、分支、合并、撤销修改和常见报错处理。以本仓库 Notes-muse 为例。

## 完整示例（可直接运行）

先看最常用的一套完整流程：把远程仓库克隆到本地，修改一个文件，提交并推送回 GitHub。在终端（Mac 用「终端」，Windows 用 Git Bash 或 PowerShell）逐行执行：

```bash
# 1. 克隆仓库到本地（第一次才需要）
git clone https://github.com/cyc1411881729-beep/Notes-muse.git
cd Notes-muse

# 2. 修改文件后，查看改了什么
git status

# 3. 把修改加入暂存区
git add .

# 4. 提交到本地仓库，写清楚这次改了什么
git commit -m "docs: 更新笔记"

# 5. 推送到 GitHub
git push

# 6. 在另一台电脑上，拉取最新内容
git pull
```

运行效果：`git push` 成功后，打开 https://github.com/cyc1411881729-beep/Notes-muse 就能看到最新提交。日常 90% 的操作就是这套：`status → add → commit → push`，换电脑先 `pull`。

---

## 基本概念

| 概念 | 含义 |
| --- | --- |
| 仓库（Repository） | 一个项目的全部文件和历史记录，如 Notes-muse |
| 本地仓库 | 电脑上的仓库副本，可以离线提交 |
| 远程仓库（Remote） | GitHub 上的仓库，默认名字叫 `origin` |
| 提交（Commit） | 一次保存的快照，带说明信息 |
| 分支（Branch） | 一条独立的开发线，默认分支是 `main` |
| 暂存区（Stage） | 提交前先挑好要提交的文件 |

三个区域的关系：工作区（改文件）→ `git add` → 暂存区 → `git commit` → 本地仓库 → `git push` → GitHub。

## 首次配置

新电脑第一次用 Git，先设置名字和邮箱（会写进每次提交记录）：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
git config --global init.defaultBranch main
```

查看配置：`git config --list`。

## 创建仓库

### 在 GitHub 网页创建

1. 登录 GitHub，右上角 `+` → New repository。
2. 填仓库名（不能有空格，用连字符，如 `Notes-muse`）。
3. 选 Public（公开）或 Private（私有）。
4. 需要的话勾选 Add a README file，然后 Create repository。

### 本地已有文件夹，推送到 GitHub

```bash
cd 项目文件夹
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main
```

`-u` 只在第一次推送时需要，之后直接 `git push`。

## 日常操作

### 查看状态和历史

```bash
git status            # 哪些文件改了、还没提交
git diff              # 具体改了什么（未暂存）
git diff --staged     # 已暂存的修改
git log --oneline     # 提交历史（简洁版）
```

### 提交和推送

```bash
git add 文件名         # 只暂存某个文件
git add .             # 暂存全部修改
git commit -m "说明"   # 提交
git push              # 推送到 GitHub
git pull              # 拉取 GitHub 上的最新内容
```

提交说明写清楚做了什么，如 `docs: 新增串口通信笔记`、`fix: 修正接线图错误`。

### .gitignore：不提交的文件

在仓库根目录建 `.gitignore`，写上不需要版本管理的文件，如编译产物、系统文件、密钥：

```gitignore
.DS_Store
*.o
*.elf
build/
.env
```

注意：**密码、密钥、Token 永远不要提交到 GitHub**，公开仓库所有人都能看到；就算之后删掉，历史记录里还在。

## 分支与合并

分支用来在不影响主线的情况下试新东西：

```bash
git branch                 # 查看分支
git switch -c 新分支名      # 新建并切换到新分支（旧写法 git checkout -b）
git switch main            # 切回主分支
git merge 新分支名          # 把新分支合并进当前分支
git branch -d 新分支名      # 删除已合并的分支
```

推送新分支到 GitHub：`git push -u origin 新分支名`。

## 撤销和回退

```bash
git restore 文件名          # 丢弃工作区修改，恢复到上次提交
git restore --staged 文件名 # 把文件移出暂存区（修改保留）
git commit --amend         # 修改最近一次提交（还没推送时用）
git revert 提交号           # 安全撤销某次提交，生成一个反向提交
git reset --hard 提交号     # 强制回退到某次提交（危险，未提交修改会丢）
```

原则：已经推送到 GitHub 的提交，用 `revert` 不要用 `reset --hard` 再强推。

## 认证：HTTPS 和 SSH

- **HTTPS**：克隆地址是 `https://github.com/...`，推送时用账号 + Personal Access Token（不是登录密码）。在 GitHub Settings → Developer settings → Personal access tokens 里生成。
- **SSH**：克隆地址是 `git@github.com:...`，先在本机生成密钥，把公钥加到 GitHub Settings → SSH and GPG keys，之后推送不用输密码。

```bash
ssh-keygen -t ed25519 -C "你的邮箱"   # 生成密钥，一路回车
cat ~/.ssh/id_ed25519.pub            # 复制输出，粘贴到 GitHub
ssh -T git@github.com                # 测试连接
```

## GitHub 网页常用功能

| 功能 | 用途 |
| --- | --- |
| README.md | 仓库首页说明，支持 Markdown |
| Issues | 记录待办、Bug、想法 |
| Pull Request | 把分支修改合并进主分支前做审查 |
| Releases | 发布版本包 |
| GitHub Pages | 把仓库发布成静态网站 |
| Actions | 自动运行测试、构建、部署 |
| Star / Fork | 收藏别人的仓库 / 复制一份到自己账号 |

## 常见问题

- **push 被拒绝（rejected）**：远程有你本地没有的提交，先 `git pull` 合并后再 `git push`。
- **合并冲突（conflict）**：两个人改了同一处，打开冲突文件，保留正确内容，删掉 `<<<<<<<`、`=======`、`>>>>>>>` 标记，再 `git add` + `git commit`。
- **提交了不该提交的大文件/密钥**：立刻在 GitHub 上作废密钥；大文件用 `.gitignore` 排除，历史清理比较麻烦，预防为主。
- **中文文件名显示乱码**：执行 `git config --global core.quotepath false`。
- **空目录不显示**：Git 不保存空目录，在目录里放一个 `README.md` 或 `.gitkeep` 文件。

## 速查表

| 命令 | 作用 |
| --- | --- |
| `git clone 地址` | 克隆远程仓库 |
| `git status` | 查看状态 |
| `git add .` | 暂存全部修改 |
| `git commit -m "说明"` | 提交 |
| `git push` / `git pull` | 推送 / 拉取 |
| `git log --oneline` | 查看历史 |
| `git switch -c 分支` | 新建并切换分支 |
| `git merge 分支` | 合并分支 |
| `git restore 文件` | 丢弃修改 |
| `git remote -v` | 查看远程仓库地址 |

## 参考

- [GitHub Docs](https://docs.github.com/)
- [Git 官方文档](https://git-scm.com/doc)
