# API 参考

本页面提供项目常用命令与配置项的说明。

## 常用命令

| 命令 | 说明 |
| --- | --- |
| `mkdocs serve` | 启动本地预览服务器，默认端口 8000 |
| `mkdocs build` | 构建静态网站到 site 目录 |
| `mkdocs gh-deploy` | 构建并部署到 GitHub Pages（本实验使用 Actions 自动部署） |

## mkdocs.yml 常用配置

| 配置项 | 说明 |
| --- | --- |
| `site_name` | 网站标题 |
| `theme.name` | 使用的主题，本实验为 material |
| `nav` | 左侧导航栏配置 |
| `docs_dir` | Markdown 文档所在目录，默认为 docs |

## 部署流程

1. 将 Markdown 源文件推送到 GitHub 的 main 分支。
2. GitHub Actions 自动执行构建。
3. 构建产物发布到 gh-pages 分支。
4. GitHub Pages 托管 gh-pages 分支中的静态文件。
