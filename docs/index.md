# 开源软件开发实验七：GitHub Actions 自动部署静态文档

欢迎来到我的个人技术文档站。本站点是《开源软件开发》课程**实验七**的实践成果，使用
**MkDocs + Material for MkDocs** 构建，并通过 **GitHub Actions** 自动构建、自动部署到
**GitHub Pages**。

## 个人信息

| 项目 | 内容 |
| --- | --- |
| 班级 | 计算机科学与技术24计科8班 |
| 姓名 | 段杰 |
| 学号 | 202403050832 |
| 仓库 | <https://github.com/ElenJager/my-docs> |
| 站点 | <https://elenjager.github.io/my-docs/> |

## 本站点包含哪些内容

- **首页**：项目介绍、技术栈说明与访问方式；
- **关于**：实验目的、个人简介与本次实验的完成情况；
- **指南**：MkDocs 环境搭建、本地预览、构建与部署的完整操作流程；
- **API 参考**：本项目使用的配置项、命令与工作流参数说明。

## 技术栈

| 环节 | 工具 | 作用 |
| --- | --- | --- |
| 文档编写 | Markdown | 用纯文本编写带格式的技术文档 |
| 静态生成 | MkDocs | 将 Markdown 转换为 HTML/CSS/JS |
| 站点主题 | Material for MkDocs | 提供导航、搜索、代码高亮、明暗主题 |
| 版本控制 | Git + GitHub | 管理源码、记录提交历史 |
| 持续部署 | GitHub Actions | 推送后自动构建并发布到 gh-pages |

## 自动部署流程

```text
本地修改 docs/*.md
        │  git push origin main
        ▼
GitHub Actions（Deploy MkDocs to GitHub Pages）
        │  ① 检出代码  ② 配置 Python 3.11
        │  ③ 安装 mkdocs-material  ④ mkdocs build
        ▼
   site/ 静态文件  ──推送──▶  gh-pages 分支
        │
        ▼
GitHub Pages  ──▶  https://elenjager.github.io/my-docs/
```

!!! tip "自动部署的好处"
    写完 Markdown 只需要 `git push`，构建、上传、发布三步全部由工作流完成，
    不再需要手工上传 HTML 文件，也不会出现"本地改了但网站没更新"的情况。

## 快速访问

1. 打开 <https://elenjager.github.io/my-docs/>；
2. 使用顶部导航在「首页 / 关于 / 指南 / API 参考」之间切换；
3. 点击右上角放大镜可以全文搜索，点击太阳/月亮图标可以切换明暗主题。

---

**文档信息**：班级：计算机科学与技术24计科8班　姓名：段杰　学号：202403050832
