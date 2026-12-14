# API 参考

本页汇总本项目涉及的**配置项、命令参数与工作流参数**，便于日后查阅与复用。

## 1. mkdocs.yml 配置项

| 配置项 | 类型 | 说明 |
| --- | --- | --- |
| `site_name` | string | 站点名称，显示在浏览器标题与页面左上角 |
| `site_description` | string | 站点描述，写入页面 `<meta>` 标签，便于搜索引擎收录 |
| `site_author` | string | 站点作者 |
| `site_url` | string | 站点正式访问地址，影响 sitemap 与相对链接 |
| `theme.name` | string | 主题名称，本实验取值为 `material` |
| `theme.palette` | list | 配色方案，可配置明暗两套并带切换按钮 |
| `theme.features` | list | 主题功能开关，如 `navigation.tabs`、`search.suggest` |
| `nav` | list | 导航结构，`- 显示名: 文件路径` |
| `markdown_extensions` | list | Markdown 扩展，如 `admonition`、`tables`、`toc` |

### 示例

```yaml
site_name: 段杰的开源技术文档站
theme:
  name: material
  language: zh
nav:
  - 首页: index.md
  - API 参考: api.md
```

## 2. MkDocs 命令

| 命令 | 参数 | 作用 |
| --- | --- | --- |
| `mkdocs new <dir>` | 目录名 | 新建一个 MkDocs 项目骨架 |
| `mkdocs serve` | `-a 127.0.0.1:8000` | 启动本地预览服务器，支持热更新 |
| `mkdocs build` | `-d site`、`--clean` | 构建静态文件，默认输出到 `site/` |
| `mkdocs gh-deploy` | `--remote-branch gh-pages` | 手工构建并推送到部署分支（本实验由 Actions 完成） |

## 3. deploy.yml 参数

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `on.push.branches` | `main` | 只有推送到 main 分支才触发 |
| `on.push.paths` | `docs/**`、`mkdocs.yml` | 只有这些路径的文件发生变化才触发 |
| `permissions.contents` | `write` | 允许工作流向仓库写入（推送 gh-pages 分支） |
| `jobs.deploy.runs-on` | `ubuntu-latest` | 运行器环境 |
| `actions/setup-python@v6.python-version` | `3.11` | 构建所用 Python 版本 |
| `github-pages-deploy-action.branch` | `gh-pages` | 部署目标分支 |
| `github-pages-deploy-action.folder` | `site` | 需要发布到该分支的目录 |

### 完整工作流

```yaml
name: Deploy MkDocs to GitHub Pages

on:
  push:
    branches:
      - main            # 仅在 main 分支推送时触发
    paths:
      - 'docs/**'       # docs 目录变化时触发
      - 'mkdocs.yml'    # 配置文件变化时触发

permissions:
  contents: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: 检出代码
        uses: actions/checkout@v5

      - name: 设置Python环境
        uses: actions/setup-python@v6
        with:
          python-version: '3.11'

      - name: 安装MkDocs及主题
        run: |
          pip install mkdocs-material

      - name: 构建静态文档
        run: |
          mkdocs build

      - name: 部署到GitHub Pages
        uses: JamesIves/github-pages-deploy-action@v4
        with:
          branch: gh-pages
          folder: site
```

## 4. 常用 Git 命令

| 命令 | 作用 |
| --- | --- |
| `git init` | 在当前目录初始化本地仓库 |
| `git status` | 查看工作区与暂存区状态 |
| `git add .` | 把所有改动加入暂存区 |
| `git commit -m "msg"` | 创建一次提交 |
| `git branch -M main` | 把当前分支重命名为 main |
| `git remote add origin <url>` | 关联远程仓库 |
| `git remote -v` | 查看已关联的远程地址 |
| `git push -u origin main` | 首次推送并建立上游关联 |
| `git log --oneline` | 查看提交历史 |

## 5. 状态码与返回值

| 返回情况 | 含义 | 处理方式 |
| --- | --- | --- |
| `Hi <用户名>! You've successfully authenticated` | SSH 认证成功 | 可正常推送 |
| `Permission denied (publickey)` | 公钥未生效 | 检查 GitHub SSH keys 与 ssh-agent |
| 工作流绿色对勾 `success` | 构建与部署均成功 | 打开站点验证页面 |
| 工作流红色叉号 `failure` | 某一步骤失败 | 展开日志定位失败步骤 |

---

**文档信息**：班级：计算机科学与技术24计科8班　姓名：段杰　学号：202403050832
