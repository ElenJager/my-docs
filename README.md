# my-docs

《开源软件开发》课程实验七 —— 基于 MkDocs + Material 主题 + GitHub Actions 的静态文档站点。

## 项目信息

| 项目 | 内容 |
| --- | --- |
| 班级 | 计算机科学与技术24计科8班 |
| 姓名 | 段杰 |
| 学号 | 202403050832 |
| 课程 | 开源软件开发（05XZ002） |

## 项目用途

使用 Markdown 编写技术文档，由 MkDocs 构建为静态网站，并通过 GitHub Actions
在每次推送到 `main` 分支时自动构建、自动发布到 `gh-pages` 分支，最终由
GitHub Pages 对外提供访问。

## 网站地址

<https://elenjager.github.io/my-docs/>

## 目录结构

```text
my-docs/
├── .github/workflows/deploy.yml   # 自动构建与部署工作流
├── docs/
│   ├── index.md                   # 首页
│   ├── about.md                   # 关于
│   ├── guide.md                   # 指南
│   └── api.md                     # API 参考
├── mkdocs.yml                     # 站点配置
└── README.md
```

## 本地运行

```bash
python -m pip install mkdocs mkdocs-material
mkdocs serve      # 预览：http://127.0.0.1:8000
mkdocs build      # 构建：输出到 site/
```

## 部署方式

推送到 `main` 分支即自动触发工作流，无需手工上传：

```bash
git add .
git commit -m "docs: 更新文档内容"
git push
```
