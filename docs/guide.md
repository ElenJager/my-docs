# 指南

本页记录从零搭建本站点的完整操作流程，命令均在 **Git Bash** 中执行，
项目目录为 `C:\Users\ASUS\Desktop\my-docs`。

## 一、准备环境

### 1. 检查 Git

```bash
git --version
```

输出形如 `git version 2.55.0.windows.3` 说明 Git 已安装。

### 2. 配置提交身份

```bash
git config --global user.name "ElenJager"
git config --global user.email "AilunMI@outlook.com"
git config --global --list
```

### 3. 安装 MkDocs 与 Material 主题

```bash
python -m pip install mkdocs mkdocs-material
python -m mkdocs --version
```

!!! note "为什么要用 python -m pip"
    `python -m pip` 明确调用**当前这个 Python 解释器**对应的 pip，
    可以避免"包装到了另一个 Python 环境里、命令却找不到"的问题。

## 二、本地编写与预览

```bash
cd /c/Users/ASUS/Desktop/my-docs
mkdocs serve
```

浏览器打开 <http://127.0.0.1:8000> 即可实时预览；修改 Markdown 保存后页面会自动刷新。

只生成静态文件、不启动服务器：

```bash
mkdocs build
```

构建结果输出到 `site/` 目录，其中是可直接发布的 HTML、CSS、JavaScript 文件。

## 三、配置站点

站点配置集中在根目录 `mkdocs.yml`：

```yaml
site_name: 段杰的开源技术文档站
theme:
  name: material
nav:
  - 首页: index.md
  - 关于: about.md
  - 指南: guide.md
  - API 参考: api.md
```

- `site_name`：浏览器标签页与页面左上角显示的站点标题；
- `theme.name: material`：使用 Material for MkDocs 主题；
- `nav`：决定顶部导航的顺序，冒号左边是显示文字，右边是 `docs/` 下的文件名。

## 四、配置自动部署工作流

工作流文件为 `.github/workflows/deploy.yml`，核心结构：

```yaml
on:
  push:
    branches:
      - main            # 仅在 main 分支推送时触发
    paths:
      - 'docs/**'       # docs 目录变化时触发
      - 'mkdocs.yml'    # 配置文件变化时触发

permissions:
  contents: write     # 允许写入 gh-pages 分支

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: '3.11'
      - run: pip install mkdocs-material
      - run: mkdocs build
      - uses: JamesIves/github-pages-deploy-action@v4
        with:
          branch: gh-pages
          folder: site
```

各步骤作用：

| 步骤 | 作用 |
| --- | --- |
| `actions/checkout@v5` | 把仓库代码检出到运行器上 |
| `actions/setup-python@v6` | 准备 Python 3.11 运行环境 |
| `pip install mkdocs-material` | 安装文档工具与主题 |
| `mkdocs build` | 把 Markdown 构建为 `site/` 静态文件 |
| `github-pages-deploy-action` | 把 `site/` 内容推送到 `gh-pages` 分支 |

## 五、推送到 GitHub

```bash
git init
git add .
git commit -m "feat: 初始化 MkDocs 文档站点与自动部署工作流"
git branch -M main
git remote add origin git@github.com:ElenJager/my-docs.git
git push -u origin main
```

推送成功后，打开仓库的 **Actions** 标签页即可看到
`Deploy MkDocs to GitHub Pages` 工作流正在运行。

## 六、常见问题

!!! warning "Permission denied (publickey)"
    公钥没有添加到 GitHub，或 `ssh-agent` 中没有加载私钥。
    依次执行 `eval "$(ssh-agent -s)"`、`ssh-add ~/.ssh/id_ed25519`，
    再用 `ssh -T git@github.com` 验证。

!!! warning "Resource not accessible by integration"
    工作流没有写权限。进入仓库 **Settings → Actions → General**，
    把 *Workflow permissions* 改为 **Read and write permissions** 并保存。

!!! warning "网站 404"
    `gh-pages` 分支还没有生成内容，或首次部署尚未完成（通常需要 1—2 分钟）。
    也可以在 **Settings → Pages** 中确认发布分支为 `gh-pages`、目录为 `/ (root)`。

---

**文档信息**：班级：计算机科学与技术24计科8班　姓名：段杰　学号：202403050832
