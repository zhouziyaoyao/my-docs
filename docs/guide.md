# 使用指南

本指南介绍如何在本地预览和构建 MkDocs 文档站点。

## 环境准备

需要安装 Python 3.11 及以上版本，并使用 pip 安装 MkDocs 与 Material 主题：

```bash
pip install mkdocs mkdocs-material
```

## 本地预览

在项目根目录（包含 mkdocs.yml 的目录）执行：

```bash
mkdocs serve
```

启动后，在浏览器访问 http://127.0.0.1:8000 即可实时预览文档。

## 构建静态文件

执行以下命令，会在 site 目录生成静态 HTML 文件：

```bash
mkdocs build
```

## 目录结构说明

- `docs/`：存放 Markdown 源文档
- `mkdocs.yml`：MkDocs 配置文件
- `site/`：构建生成的静态网站文件（自动生成，无需手动修改）
