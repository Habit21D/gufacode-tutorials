# Git 命令速查表（中文完整版）

> 收藏本页，Git 日常操作一查就懂。系统学习 → [古法编程 · Git 版本控制教程](https://www.gufacode.com/git/index.html)

Git 是目前最主流的分布式版本控制系统。本速查表按使用频率与场景整理，覆盖从入门到进阶的常用命令。

---

## 一、初始化与配置

| 命令 | 说明 |
|------|------|
| `git init` | 在当前目录初始化仓库 |
| `git clone <url>` | 克隆远程仓库 |
| `git clone <url> <dir>` | 克隆到指定目录 |
| `git config --global user.name "名字"` | 设置全局用户名 |
| `git config --global user.email "邮箱"` | 设置全局邮箱 |
| `git config --list` | 查看所有配置 |
| `git config --global core.editor "vim"` | 设置默认编辑器 |

## 二、日常提交流程

| 命令 | 说明 |
|------|------|
| `git status` | 查看工作区状态 |
| `git add <file>` | 暂存指定文件 |
| `git add .` | 暂存所有改动 |
| `git add -p` | 交互式选择要暂存的代码块 |
| `git commit -m "信息"` | 提交暂存区 |
| `git commit -am "信息"` | 暂存已跟踪文件并提交（跳过 add） |
| `git commit --amend` | 修改最后一次提交 |

> ⚠️ `--amend` 会改写提交历史，已推送到远程的提交不要随意 amend。

## 三、分支管理

| 命令 | 说明 |
|------|------|
| `git branch` | 列出本地分支 |
| `git branch -a` | 列出所有分支（含远程） |
| `git branch <name>` | 新建分支 |
| `git checkout <name>` | 切换分支 |
| `git switch <name>` | 切换分支（新语法，更直观） |
| `git checkout -b <name>` | 新建并切换 |
| `git switch -c <name>` | 新建并切换（新语法） |
| `git branch -d <name>` | 删除已合并分支 |
| `git branch -D <name>` | 强制删除分支 |
| `git merge <name>` | 合并指定分支到当前分支 |
| `git rebase <name>` | 变基到指定分支 |

## 四、远程仓库

| 命令 | 说明 |
|------|------|
| `git remote -v` | 查看远程仓库地址 |
| `git remote add origin <url>` | 添加远程仓库 |
| `git fetch` | 拉取远程更新（不合并） |
| `git pull` | 拉取并合并（= fetch + merge） |
| `git pull --rebase` | 拉取并变基（历史更干净） |
| `git push` | 推送到远程 |
| `git push -u origin <branch>` | 首次推送并建立跟踪 |
| `git push --force-with-lease` | 安全强推（比 --force 更安全） |

## 五、查看与撤销

| 命令 | 说明 |
|------|------|
| `git log` | 查看提交历史 |
| `git log --oneline --graph` | 精简图形化历史 |
| `git diff` | 查看未暂存改动 |
| `git diff --staged` | 查看已暂存改动 |
| `git restore <file>` | 撤销工作区改动 |
| `git restore --staged <file>` | 取消暂存 |
| `git reset --soft HEAD~1` | 撤销提交、保留改动在暂存区 |
| `git reset --hard HEAD~1` | 撤销提交并丢弃改动（危险） |
| `git revert <commit>` | 生成一个反向提交（安全撤销已推送内容） |

> ⚠️ `reset --hard` 会永久丢失未提交改动，操作前务必确认。

## 六、暂存与救急

| 命令 | 说明 |
|------|------|
| `git stash` | 暂存当前改动 |
| `git stash pop` | 恢复最近一次暂存 |
| `git stash list` | 查看暂存列表 |
| `git cherry-pick <commit>` | 挑选某个提交应用到当前分支 |
| `git reflog` | 查看所有操作记录（找回丢失的提交） |

---

## 常见场景速查

**改错了分支想撤回**：`git switch 正确分支` → `git stash pop`

**提交信息写错了**：`git commit --amend -m "新信息"`（未推送时）

**想撤销一次已推送的提交**：`git revert <commit>`（保留历史、安全）

**误删分支想找回**：`git reflog` 找到 commit → `git branch <name> <commit>`

---

📖 **想真正吃透 Git 的原理与工作流？** 本速查表只是备忘，完整的分支模型、rebase 实战、团队协作规范请看：

👉 [**古法编程 · Git 版本控制完全教程**](https://www.gufacode.com/git/index.html)（10 章，含详细名词解释，完全免费）

更多免费中文编程教程 → [www.gufacode.com](https://www.gufacode.com)
