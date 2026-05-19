# Git 与 GitHub 完全指南

> 写给 blackboy：一份用你自己的项目做示范的 Git 实战教程
>
> 作者：Hermes Agent（基于 4Llover 账号实际配置）
> 最后更新：2026-05-19

---

## 目录

1. [为什么你需要 Git？](#1-为什么你需要-git)
2. [10 分钟搞懂核心概念](#2-10-分钟搞懂核心概念)
3. [环境配置（一次性操作）](#3-环境配置一次性操作)
4. [场景一：把本地项目推送到 GitHub](#4-场景一把本地项目推送到-github)
5. [场景二：日常修改 → 提交 → 推送](#5-场景二日常修改--提交--推送)
6. [场景三：查看历史记录](#6-场景三查看历史记录)
7. [场景四：回退到之前的版本](#7-场景四回退到之前的版本)
8. [场景五：从 GitHub 克隆到另一台电脑](#8-场景五从-github-克隆到另一台电脑)
9. [.gitignore：管好什么该提交、什么不该提交](#9-gitignore管好什么该提交什么不该提交)
10. [多账号管理（blackboy-ljt + 4Llover）](#10-多账号管理blackboy-ljt--4llover)
11. [你的完整工作流（建议收藏）](#11-你的完整工作流建议收藏)
12. [常见问题与解决](#12-常见问题与解决)
13. [命令速查表](#13-命令速查表)

---

## 1. 为什么你需要 Git？

### 你（blackboy）面临的真实问题

- PaleoMag Tool 改了一个排序 bug，三个月后忘了怎么改的，想回退 → 没记录
- 胖岭剖面数据处理脚本在实验室电脑上，回到宿舍想继续改 → 对不上版本
- 学术 Hermes 包要发给同学，改了十几个版本，不知道哪个是最新 → 混乱
- 写论文的时候删了一段觉得没用的段落，第二天发现那一段其实很重要 → 找不回来

**Git 就是用来解决这些问题的。**

### Git 能帮你做什么

| 问题 | Git 方案 |
|------|----------|
| 代码/数据改坏了想回退 | `git checkout` / `git revert` — 一键回到任何历史版本 |
| 办公室 ↔ 宿舍同步 | `git push` + `git pull` — 推送一次，任何地方拉取 |
| 想看看之前改了什么 | `git log` + `git diff` — 每次修改都有记录 |
| 担心改坏主线代码 | `git branch` — 开分支实验，满意了再合并 |
| 发给同学/导师 | GitHub 链接 — 别人直接下载或克隆 |
| 多人合作写论文 | GitHub Issues + Pull Request — 谁改了什么一清二楚 |

### 为什么选 GitHub？

- 免费，私有仓库也不限数量
- 全球最大的代码托管平台
- 你所有的项目（paleomag-tool、学术包、数据脚本）都能集中管理
- 相当于代码的"百度网盘 + 版本历史 + 协作平台"

---

## 2. 10 分钟搞懂核心概念

### 2.1 四个区域

这是 Git 最核心的概念。不理解这个就看不懂任何 Git 操作。

```
你的电脑                                           GitHub 服务器
┌─────────────────────────────────┐              ┌──────────────┐
│                                 │              │              │
│  [工作区] ──add──▶ [暂存区]     │              │  [远程仓库]   │
│  Working    │     Staging      │──commit──▶   │  Remote      │
│  Directory  │◀──reset── Area   │              │  Repository  │
│             │                  │              │              │
│  你的文件    │   准备提交的      │──push──────▶│  GitHub 上的  │
│  直接修改    │   文件列表        │◀──pull──────│  仓库         │
│             │                  │              │              │
└─────────────┴──────────────────┘              └──────────────┘
                      │                               ▲
                      └────── [本地仓库] ──────────────┘
                            Local Repository
                            已提交的所有版本
```

简单理解：

- **工作区**：你正在编辑的文件。`E:\Git\` 这个文件夹就是工作区。
- **暂存区**：你告诉 Git "下次提交要包含这些文件"。相当于购物车。
- **本地仓库**：你电脑上的 `.git` 隐藏文件夹，存着所有历史版本。
- **远程仓库**：GitHub 上的仓库。`https://github.com/4Llover/Git` 就是远程仓库。

### 2.2 三个关键操作

```
git add     →  工作区 → 暂存区    "我要提交这些文件"
git commit  →  暂存区 → 本地仓库  "确定保存，生成一个版本"
git push    →  本地仓库 → 远程    "上传到 GitHub"
git pull    →  远程 → 本地         "从 GitHub 下载最新版本"
```

### 2.3 commit 是什么？

commit = 一个**快照**。每次 `git commit`，Git 把你的全部文件拍一张照片存起来。

每个 commit 有一个独一无二的 ID（如 `a1b2c3d`），你可以随时回到任何一个 commit 的状态。

**好的 commit 习惯**：每次 commit 只做一件事。不要攒了 50 个修改一起提交。

```
✅ 好的 commit: "修复排序 bug：setSortingEnabled → 自定义 header 排序"
❌ 差的 commit: "改了很多东西"
```

### 2.4 branch 是什么？

分支 = 一条独立的开发线。默认分支叫 `main`（以前叫 `master`）。

```
main:     A ── B ── C ── D  （稳定版本）
                        │
feature:                 └── E ── F （实验新功能，不影响 main）
```

你可以在 `feature` 分支上随便改，改坏了也不影响 `main`。等改好了，合并回 `main`。

---

## 3. 环境配置（一次性操作）

### 3.1 安装 Git

WSL（你已经在用）：
```bash
sudo apt update && sudo apt install git -y
```

Windows 端也能直接装：下载 https://git-scm.com/download/win

### 3.2 配置用户名和邮箱

```bash
# 查看当前配置
git config --global user.name
git config --global user.email

# 设置（你当前的配置）
git config --global user.name "4Llover"
git config --global user.email "kristynguyenu8111@gmail.com"
```

> ⚠️ 这个配置会出现在每个 commit 里。别人在 GitHub 上看到你的 commit 时，显示的就是这个名字和邮箱。

### 3.3 配置 SSH（免密推送）

你已经配好了。回顾一下做了什么：

```bash
# 1. 生成 SSH Key
ssh-keygen -t ed25519 -C "kristynguyenu8111@gmail.com" -f ~/.ssh/id_ed25519_4llover

# 2. 把公钥添加到 GitHub
cat ~/.ssh/id_ed25519_4llover.pub
# 打开 https://github.com/settings/ssh/new → 粘贴 → Add SSH Key

# 3. SSH config（~/.ssh/config）
Host github-4llover
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_4llover

# 4. 测试连接
ssh -T github-4llover
# 输出: Hi 4Llover! You've successfully authenticated.
```

### 3.4 验证全部配置

```bash
git config --global user.name    # 4Llover
git config --global user.email   # kristynguyenu8111@gmail.com
ssh -T github-4llover            # Hi 4Llover! ...
```

三行都对就代表配好了。

---

## 4. 场景一：把本地项目推送到 GitHub

这是你第一次把一个项目上传到 GitHub。以你之前的 paleomag-tool 为例：

### 第一步：确保项目有 .gitignore

`.gitignore` 告诉 Git **哪些文件不要管**。比如 Python 的缓存文件、虚拟环境、打包产物。

```bash
# 在项目根目录创建 .gitignore
# 至少包含这些：
__pycache__/
*.pyc
.hermes/
*.bak
dist/
build/
.env
```

> 详细解释见 [第 9 节](#9-gitignore管好什么该提交什么不该提交)

### 第二步：初始化

```bash
cd /mnt/e/Hermes\ Folder/projects/你的项目名

# 把这个文件夹变成 Git 仓库（只执行一次）
git init

# 所有文件加入暂存区
git add .

# 创建第一个 commit
git commit -m "首次提交：项目初始化"
```

### 第三步：在 GitHub 上创建仓库

打开 https://github.com/new
- Repository name: 你的项目名
- 选 Public 或 Private
- **不要勾选** "Add a README"（本地已经有了）
- 点 Create repository

> 也可以用 `gh` CLI 命令行创建，但你目前没配置。

### 第四步：关联远程仓库并推送

```bash
# 添加远程仓库地址（只需做一次）
git remote add origin github-4llover:4Llover/你的项目名.git

# 注意：这里用 github-4llover 而不是 github.com
# 因为你的 SSH config 里定义了这个别名，指向不同的 Key

# 如果默认分支是 master 而不是 main
git branch -M main

# 推送！
git push -u origin main
```

`-u` 参数会把本地 `main` 和远程 `main` 绑定。之后只需要 `git push`，不用再写 `origin main`。

### 实机演示：E:\Git 这个仓库

你现在看的教程就在 `E:\Git` 里。我们创建它的完整过程：

```bash
# 1. 初始化
cd /mnt/e/Git
git init

# 2. GitHub 上创建了 4Llover/Git 仓库

# 3. 关联远程
git remote add origin github-4llover:4Llover/Git.git
git branch -M main

# 4. 添加文件并推送
git add README.md
git commit -m "Initial commit"
git push -u origin main
```

现在这个教程文件也在这里。等写完教程，执行的就是"场景二"的操作。

---

## 5. 场景二：日常修改 → 提交 → 推送

这是你**最高频**的操作。每次改完代码、写完文档后都要走这个流程。

### 标准三步走

```bash
# 第一步：看看改了什么
git status

# 第二步：加入暂存区
git add .    # 添加所有修改的文件
# 或
git add 文件名  # 只添加特定文件

# 第三步：提交
git commit -m "描述你做了什么修改"

# 第四步：推送到 GitHub
git push
```

### 完整实例

假设你修了 PaleoMag Tool 的排序 bug：

```bash
cd /mnt/e/Hermes\ Folder/projects/paleomag-tool

# 看看改了什么
git status
# 输出：
# modified:   src/gui/main_window.py
# modified:   src/models/dataframe_model.py

# 查看具体改了什么
git diff

# 加入暂存区
git add src/gui/main_window.py src/models/dataframe_model.py

# 提交
git commit -m "修复排序 bug：移除 setSortingEnabled，改用自定义 header 排序"

# 推送
git push
```

### commit 信息怎么写？

格式：`动词 + 做了什么 + （可选）原因`

```
✅ 好的 commit 信息：
"修复 PyInstaller 打包后 frozen path 找不到 /src 的问题"
"新增 .asc 文件解析功能，支持 KLY 桥数据格式"
"更新 .gitignore，排除 __pycache__ 和 .hermes/"

❌ 差的 commit 信息：
"fix"
"update"
"改了一些 bug 和一些功能"
"20260519"
```

建议用中文写，因为你的项目是给自己和同学用的。

### 快捷操作（熟练后用）

```bash
# 一次性添加所有修改并提交
git add . && git commit -m "描述修改" && git push

# 如果只是修改已有文件（没有新增文件），可以跳过 add
git commit -am "描述修改" && git push
# ⚠️ -am 只对已被跟踪的文件有效。新文件还是需要 git add
```

---

## 6. 场景三：查看历史记录

### 查看提交历史

```bash
# 基本查看
git log

# 简洁版（一行一条）
git log --oneline

# 最近 5 条
git log --oneline -5

# 图形化（有分支时特别好用）
git log --oneline --graph --all
```

### 查看某次提交改了什么

```bash
# 查看最近一次提交的修改
git show

# 查看特定 commit 的修改
git show a1b2c3d   # 替换成实际的 commit ID

# 查看某个文件的历史修改记录
git log -- 文件名
git log -- src/gui/main_window.py
```

### 查看当前未提交的修改

```bash
# 工作区和暂存区的差异（你改了但还没 add 的）
git diff

# 暂存区和最近一次 commit 的差异（add 了但还没 commit 的）
git diff --staged
```

### GitHub 网页上也能看

打开 https://github.com/4Llover/Git/commits/main 就能看到所有提交记录，比命令行更直观。

---

## 7. 场景四：回退到之前的版本

这是 Git 最实用的功能之一。改错了不要慌。

### 7.1 文件还没 add（只在工作区）

```bash
# 放弃单个文件的修改，回到最近一次 commit 的状态
git checkout -- 文件名

# 放弃所有修改
git checkout -- .
```

### 7.2 已经 add 了但还没 commit

```bash
# 把文件从暂存区撤回工作区（不丢修改）
git reset HEAD 文件名

# 然后如果想完全放弃
git checkout -- 文件名
```

### 7.3 已经 commit 了但还没 push

```bash
# 撤销最近一次 commit，修改回到暂存区（不丢代码）
git reset --soft HEAD~1

# 撤销最近一次 commit，修改回到工作区（不丢代码）
git reset HEAD~1

# 完全删除最近一次 commit 和修改（危险！慎用）
git reset --hard HEAD~1
```

### 7.4 已经 push 了——用 revert

push 之后不要用 reset（会跟 GitHub 上的历史冲突）。用 revert：

```bash
# 创建一个新的 commit，内容是"撤销某次 commit 的修改"
git revert a1b2c3d    # 要撤销的 commit ID
git push
```

### 7.5 回到很久以前的某个版本（临时查看）

```bash
# 查看历史
git log --oneline

# 切换到某个历史版本（只读，别改）
git checkout a1b2c3d

# 看完后回到最新版本
git checkout main
```

### 总结：回退决策树

```
改错了想回退
    │
    ├── 还没 add？         →  git checkout -- 文件名
    ├── 已经 add？         →  git reset HEAD 文件名 → git checkout -- 文件名
    ├── 已 commit，未 push？ →  git reset --soft HEAD~1
    └── 已 push？          →  git revert commit-ID → git push
```

---

## 8. 场景五：从 GitHub 克隆到另一台电脑

你的实验室台式机和宿舍笔记本之间同步代码。

### 在另一台电脑上

```bash
# 先用你的 SSH config（WSL 环境）
# 确认 ~/.ssh/config 里有 github-4llover 配置

# 克隆
git clone github-4llover:4Llover/仓库名.git

# 例如：
git clone github-4llover:4Llover/paleomag-tool.git
```

### 每次用之前

```bash
cd 项目目录
git pull    # 拉取最新版本
```

### 典型同步流程

```
实验室电脑：写代码 → git add → git commit → git push
                                          ↓
宿舍笔记本：                             git pull → 继续写
                                          ↓
                          git add → git commit → git push
                                          ↓
实验室电脑：                             git pull → 继续写
```

**黄金规则：每次开始工作前，先 `git pull`。** 避免冲突。

---

## 9. .gitignore：管好什么该提交、什么不该提交

不是所有文件都应该上传到 GitHub。

### 应该提交的

- 源代码（`.py`, `.js`, `.html`, `.css`）
- 配置文件（`config.yaml`, `requirements.txt`）
- 文档（`.md`, `.txt`）
- 数据文件（如果不大的话）
- 许可证（`LICENSE`）

### 不应该提交的

- `__pycache__/` 和 `*.pyc` — Python 自动生成的缓存
- `.hermes/` — Hermes Agent 的本地数据
- `dist/` 和 `build/` — 打包产物
- `.env` — 可能包含 API Key 等敏感信息
- `*.bak` — 备份文件
- 虚拟环境（`venv/`, `.venv/`）
- 大数据文件（>100MB，GitHub 有限制）

### 你的标准 .gitignore

```gitignore
# Python
__pycache__/
*.py[cod]
*.egg-info/
dist/
build/

# 虚拟环境
venv/
.venv/

# Hermes
.hermes/

# 备份
*.bak
*~

# 敏感信息
.env

# IDE
.vscode/
.idea/

# 系统文件
Thumbs.db
.DS_Store
```

把这个文件放在项目根目录，Git 会自动忽略里面的内容。

### 如果已经提交了不该提交的文件

```bash
# 先从 Git 跟踪中移除（不删除本地文件）
git rm --cached 文件名

# 然后 .gitignore 里加上它
# 最后提交
git add .gitignore
git commit -m "从仓库移除不该跟踪的文件"
git push
```

---

## 10. 多账号管理（blackboy-ljt + 4Llover）

你有两个 GitHub 账号。怎么管？

### 你的配置

| | 账号1 | 账号2 |
|---|---|---|
| 用户名 | blackboy-ljt | **4Llover（当前使用）** |
| 邮箱 | ljt_4llover@163.com | kristynguyenu8111@gmail.com |
| SSH Key | `~/.ssh/id_ed25519_blackboy` | `~/.ssh/id_ed25519_4llover` |
| SSH 别名 | `github-blackboy` | `github-4llover` |

### SSH Config（~/.ssh/config）

```
Host github-4llover
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_4llover

Host github-blackboy
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_blackboy
```

### 怎么切换？

**全局 Git 配置是 4Llover。大部分项目用 4Llover 就够了。**

如果某个项目需要用 blackboy-ljt：

```bash
# 进入那个项目文件夹
cd /mnt/e/某个项目

# 只在这个项目里用 blackboy-ljt
git config user.name "blackboy-ljt"
git config user.email "ljt_4llover@163.com"

# 改 remote（把 github-4llover 换成 github-blackboy）
git remote set-url origin github-blackboy:blackboy-ljt/仓库名.git
```

### 检查当前项目用哪个账号

```bash
git config user.name     # 全局设置（4Llover）
git config user.email    # kristynguyenu8111@gmail.com
git remote -v            # 看 remote 指向哪个别名
```

---

## 11. 你的完整工作流（建议收藏）

### 日常工作流（每天都要用的）

```bash
# 1. 开始工作前：拉取最新版本
cd 项目目录
git pull

# 2. 写代码 / 改文件 / 处理数据 ...

# 3. 看看改了什么
git status

# 4. 提交
git add .
git commit -m "描述这次改了什么"

# 5. 推送（可以攒几次 commit 一起 push）
git push
```

### 新项目初始化（第一次创建）

```bash
# 1. 创建 .gitignore
# 把第 9 节的标准 .gitignore 复制过去

# 2. 初始化
cd 项目目录
git init
git add .
git commit -m "首次提交"

# 3. GitHub 上创建仓库
# https://github.com/new → 不要勾选 README

# 4. 关联并推送
git remote add origin github-4llover:4Llover/仓库名.git
git branch -M main
git push -u origin main
```

### 发版本（阶段性成果）

当你觉得项目到了一个稳定版本，打个 tag：

```bash
git tag -a v1.0 -m "第一个稳定版：基本功能完成"
git push origin v1.0
```

GitHub 上会自动生成 Release 页面，别人可以下载这个版本的 zip 包。

### 实验新功能（不影响主线）

```bash
# 创建并切换到新分支
git checkout -b experiment

# 在这个分支上随便改...
git add .
git commit -m "实验：新的退磁分析算法"

# 推送分支到 GitHub
git push -u origin experiment

# 如果实验失败了，回到 main
git checkout main

# 如果实验成功了，合并回 main
git checkout main
git merge experiment
git push

# 删除实验分支
git branch -d experiment
git push origin --delete experiment
```

---

## 12. 常见问题与解决

### Q1: git push 报 "Permission denied (publickey)"

**原因**：SSH Key 没配好，或者 Key 没添加到 GitHub。

**解决**：
```bash
# 1. 测试 SSH 连接
ssh -T github-4llover

# 2. 如果失败，检查 key 是否存在
ls -la ~/.ssh/id_ed25519_4llover*

# 3. 如果 key 存在但连接失败，检查是否添加到 GitHub
cat ~/.ssh/id_ed25519_4llover.pub
# 打开 https://github.com/settings/ssh/new
# 如果已经添加过，删掉旧的重新添加
```

### Q2: git push 报 "failed to push some refs"

**原因**：GitHub 上的版本比你本地新，拒绝覆盖。

**解决**：
```bash
git pull --rebase    # 先拉取合并
git push             # 再推送
```

### Q3: "You have divergent branches"

**原因**：本地和远程各走了不同的路。通常是因为你在两台电脑上改了同一个文件。

**解决**：
```bash
git pull --rebase
# 如果有冲突，手动解决后
git add .
git rebase --continue
git push
```

> 如果你一个人用，这种情况很少发生。养成 `git pull` 再开始工作的习惯就行。

### Q4: commit 了不该 commit 的大文件

**解决**：
```bash
# 撤销最近一次 commit（保留文件修改）
git reset --soft HEAD~1

# 把大文件从暂存区移走
git reset HEAD 大文件名

# 在 .gitignore 里加上这个文件
echo "大文件名" >> .gitignore

# 重新提交
git add .gitignore
git commit -m "排除大文件"
git push
```

### Q5: 想把整个仓库删了重来

**本地**：
```bash
rm -rf .git      # 删除 Git 仓库（不删文件）
git init          # 重新初始化
```

**GitHub**：打开仓库 → Settings → 拉到最下面 → Delete this repository

### Q6: 忘了自己在哪个分支

```bash
git branch        # 查看本地分支，前面有 * 的就是当前分支
git status        # 也会显示当前分支
```

---

## 13. 命令速查表

### 最常用（每天用）

| 命令 | 作用 |
|------|------|
| `git status` | 查看改了哪些文件 |
| `git add .` | 所有修改加入暂存区 |
| `git add 文件名` | 指定文件加入暂存区 |
| `git commit -m "信息"` | 提交到本地仓库 |
| `git push` | 推送到 GitHub |
| `git pull` | 从 GitHub 拉取最新版本 |

### 查看历史

| 命令 | 作用 |
|------|------|
| `git log --oneline` | 简洁版提交历史 |
| `git log --oneline -10` | 最近 10 条 |
| `git diff` | 查看未暂存的修改 |
| `git diff --staged` | 查看已暂存的修改 |
| `git show` | 查看最近一次提交的详情 |
| `git show a1b2c3d` | 查看某次提交的详情 |

### 回退

| 命令 | 作用 |
|------|------|
| `git checkout -- 文件名` | 放弃工作区修改 |
| `git reset HEAD 文件名` | 从暂存区撤回 |
| `git reset --soft HEAD~1` | 撤销最近一次 commit（保留修改） |
| `git revert a1b2c3d` | 创建新 commit 来撤销旧 commit（已 push 时用） |

### 分支

| 命令 | 作用 |
|------|------|
| `git branch` | 查看分支 |
| `git branch 分支名` | 创建分支 |
| `git checkout 分支名` | 切换分支 |
| `git checkout -b 分支名` | 创建并切换到新分支 |
| `git merge 分支名` | 合并分支到当前分支 |
| `git branch -d 分支名` | 删除本地分支 |

### 远程仓库

| 命令 | 作用 |
|------|------|
| `git remote -v` | 查看远程仓库地址 |
| `git remote add origin 地址` | 添加远程仓库 |
| `git remote set-url origin 地址` | 修改远程仓库地址 |
| `git clone 地址` | 克隆仓库 |
| `git push -u origin main` | 首次推送并绑定分支 |

### 多账号

| 命令 | 作用 |
|------|------|
| `ssh -T github-4llover` | 测试 4Llover 连接 |
| `ssh -T github-blackboy` | 测试 blackboy-ljt 连接 |
| `git config user.name` | 查看当前项目的用户名 |
| `git config user.email` | 查看当前项目的邮箱 |

---

## 实战练习

现在，用这个仓库 `E:\Git` 来练习以下操作：

1. **查看状态**：`git status`
2. **查看历史**：`git log --oneline`
3. **创建一个新文件** `练习笔记.md`，随便写几行内容
4. **查看修改**：`git status` → 看到新文件 → `git diff`
5. **提交**：`git add 练习笔记.md` → `git commit -m "练习：添加笔记文件"`
6. **推送**：`git push`
7. **去 GitHub 确认**：打开 https://github.com/4Llover/Git 看看你的文件在不在

练完这 7 步，你就掌握了 90% 日常会用的 Git 操作。

---

> 这份教程本身就托管在 Git 上。当你读到这一行时，它已经经历了 `git add` → `git commit` → `git push` 的完整流程。
>
> GitHub 地址：https://github.com/4Llover/Git
>
> 有任何问题，直接问 Hermes。
