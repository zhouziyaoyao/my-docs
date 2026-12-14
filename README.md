# 开源软件开发课程文档（my-docs）

基于 MkDocs + Material 主题搭建的静态文档站点，使用 GitHub Actions 自动构建并部署到 GitHub Pages。

## 项目结构

```text
my-docs/
├── .github/workflows/deploy.yml   # GitHub Actions 自动部署工作流
├── docs/                           # Markdown 源文档
│   ├── index.md                    # 首页
│   ├── about.md                    # 关于
│   ├── guide.md                    # 使用指南
│   └── api.md                      # API 参考
├── mkdocs.yml                      # MkDocs 配置文件
└── README.md                       # 项目说明
