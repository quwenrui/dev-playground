# dev-playground

个人开发试验场：放小实验、练习代码和随手项目的一个公开仓库。

- 仓库：https://github.com/quwenrui/dev-playground
- 默认分支：`main`
- 本地目录：`D:\projects\dev-playground`

## 目录约定

| 路径 | 用途 |
|------|------|
| `experiments/` | 小实验、验证性代码，一个实验一个子目录 |
| `notes/` | 学习笔记、踩坑记录、命令备忘 |

## 快速开始

### 环境要求

- Git 2.x
- （可选）GitHub CLI `gh`，用来建仓库、开 PR、看 Actions

### 克隆仓库

```bash
git clone https://github.com/quwenrui/dev-playground.git
cd dev-playground
```

已有本地目录时，只需确认远程地址：

```bash
git remote -v        # 应指向 https://github.com/quwenrui/dev-playground.git
git status -sb       # 应显示 ## main...origin/main
```

首次提交前配好身份（本机已配置过可跳过）：

```bash
git config --global user.name  "quwenrui"
git config --global user.email "373167787+quwenrui@users.noreply.github.com"
```

## 日常怎么用

### 1. 添加一个新实验

```bash
mkdir -p experiments/2026-12-24-示例
cd experiments/2026-12-24-示例
# 写代码、跑通，然后回到仓库根目录
```

### 2. 提交并推送

```bash
git add -A
git commit -m "feat(experiments): 新增 xxx 示例"
git push            # 已配置凭据，无需重复登录
```

提交信息用「类型(范围): 描述」的格式，类型取 `feat` / `fix` / `docs` / `chore` / `refactor`。

### 3. 在分支上改，再开 PR

直接改 `main` 适合个人随手提交；改动稍大时建议走分支：

```bash
git switch -c feat/xxx
# 修改...
git add -A && git commit -m "feat: xxx"
git push -u origin feat/xxx
gh pr create --fill        # 用提交信息自动填 PR 标题和描述
gh pr checks --watch       # 可选：等 CI 结果
```

### 4. 拉取最新代码

```bash
git pull --rebase
```

## 用 GitHub CLI

本机 `gh` 已登录账号 `quwenrui`，常用命令：

```bash
gh repo view --web                 # 在浏览器打开仓库
gh issue list                      # 查看 issue
gh pr list                         # 查看 PR
gh run list --limit 10             # 查看 Actions 运行记录
gh run view <run-id> --log-failed  # 只看失败步骤的日志
```

若遇到 `gh` 报网络超时，多半是本机代理拦截了 `github.com`，给命令加上直连环境：

```bash
NO_PROXY='*' HTTPS_PROXY= HTTP_PROXY= gh repo view --web
```

## 常见问题

**push 时提示认证失败？**

凭据由 `gh auth git-credential` 提供，重新登录即可：

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
```

**403 `Resource not accessible by integration`？**

当前令牌缺少 `repo` 写权限。需要带 `repo`、`workflow`、`read:org` 权限的 classic PAT，再导入：

```bash
gh auth login --hostname github.com --git-protocol https --with-token < token.txt
gh auth status     # 确认 Token scopes 包含 repo
```

**想收回访问权限？**

到 https://github.com/settings/tokens 删除对应令牌，然后在本机重新生成、重新导入。

## 许可

暂未指定开源许可证，默认保留所有权利。如需开源，再补一个 `LICENSE` 文件。
