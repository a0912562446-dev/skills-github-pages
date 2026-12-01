---
title: "本地 Git 命令行实战记录"
date: 2026-12-01
---

## 今天配置了什么

在本地电脑安装了 GitHub CLI（`gh`）并完成账号授权登录，同时配置好了全局 Git 身份信息：

- `user.name` 和 `user.email`：为每次本地提交署名
- `init.defaultBranch = main`：让本地默认分支与 GitHub 保持一致
- `gh auth setup-git`：让本地 HTTPS 推送拉取自动复用 GitHub 登录凭据

## Git 四个区域的流转

通过把仓库 `clone` 到本地练习，理解了文件从本地修改到同步上云的四个阶段：

1. **工作区（Working Directory）**：刚新建或修改文件时所在的地方，此时 `git status` 会提示 `Untracked` 或 `modified`。
2. **暂存区（Staging Area）**：执行 `git add` 后，把准备纳入下一次提交的改动放进“待提交清单”。
3. **本地仓库（Local Repository）**：执行 `git commit` 后，生成一条带作者与说明的本地版本快照，**此时改动只存在于本机，GitHub 上还看不到**。
4. **远程仓库（Remote / GitHub）**：执行 `git push` 后，本地分支与提交才会真正上传到 GitHub。
