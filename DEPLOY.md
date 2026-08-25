# 部署到 GitHub Pages

## 方法一：GitHub CLI（推荐，操作最少）

本机尚未安装 `gh`，先安装并登录：

```bash
brew install gh
gh auth login        # 按提示用浏览器登录 GitHub
```

然后在仓库目录推送：

```bash
cd /Users/baixiaobai/视频号带货项目/agent-showcase
git remote add origin https://github.com/<你的用户名>/agent-showcase.git
git branch -M main
git push -u origin main
```

创建 Pages（一次）：

```bash
gh repo create agent-showcase --public --source=. --push
gh api repos/<你的用户名>/agent-showcase/pages -X POST \
  -f "source[branch]=main" -f "source[path]=/"
```

完成后访问：

```
https://<你的用户名>.github.io/agent-showcase/
```

## 方法二：网页手动创建（无需命令行登录）

1. 打开 https://github.com/new ，仓库名填 `agent-showcase`，选 **Public**，勾选
   "Add a README file"，创建。
2. 在本机推送：

```bash
cd /Users/baixiaobai/视频号带货项目/agent-showcase
git remote add origin https://github.com/<你的用户名>/agent-showcase.git
git branch -M main
git push -u origin main
```

   推送时提示输入用户名和 Personal Access Token（代替密码）。

3. 打开仓库页面 → **Settings → Pages** → Source 选 `Deploy from a branch`，
   分支选 `main`、目录 `/ (root)` → Save。
4. 等 1-2 分钟，访问：

```
https://<你的用户名>.github.io/agent-showcase/
```

## 说明

- 仓库必须是 **Public**，Pages 才能公开展示（Private 仓库需付费）。
- 文件更新后：`git add -A && git commit -m "update" && git push` 即可自动重新部署。
