# AGENTS.md

本文档为 AI 编程助手提供项目专属的上下文与指南，帮助更好地理解和维护此代码库。

---

## 项目概述

这是一个基于 **Octopress** 的静态博客站点，由 **Jekyll** 驱动。站点标题为「I'm Angelo」，作者 GaoChao。博客包含技术文章、关于页面和归档功能。

---

## 技术栈

| 类型 | 技术 |
|------|------|
| 博客框架 | Octopress (Jekyll) |
| 前端 | HTML5, CSS, JavaScript |
| 脚本库 | jQuery 2.2.4, Fancybox |
| 字体 | Google Fonts (PT Serif, PT Sans, Open Sans) |
| 评论 | Disqus |
| 构建 | Ruby (Rake) |
| CI | Travis CI |

---

## 项目结构

```
/
├── about/              # 关于页面
├── assets/             # 静态资源
├── blog/               # 博客文章及归档
├── images/             # 图片资源
├── javascripts/        # 前端脚本
├── stylesheets/        # 样式表 (screen.css)
├── .themes/            # Octopress 主题源码
│   └── classic/        # 经典主题
│       └── source/
│           ├── _includes/   # Liquid 模板片段
│           ├── _layouts/   # 布局模板
│           └── blog/       # 博客相关模板
├── index.html          # 首页（生成后的静态页）
├── atom.xml            # RSS 订阅
└── sitemap.xml         # 网站地图
```

---

## 构建与部署

### 构建命令

```bash
bundle exec rake install    # 安装主题依赖
bundle exec rake generate   # 生成静态站点
```

### 本地开发

- 项目使用 `.powrc` 支持 Pow 服务器
- 可配合 RVM 管理 Ruby 版本（Travis 使用 Ruby 2.7 / 3.0）

### 部署相关

- `.slugignore` 用于指定部署时忽略的文件
- 输出为静态 HTML，可部署到 GitHub Pages、Heroku 等

---

## 编码规范

遵循 `.editorconfig` 配置：

- **Ruby 文件** (*.rb, Rakefile, Gemfile, config.ru): 2 空格缩进
- 使用 `indent_style = space`, `indent_size = 2`

---

## 常见修改指南

### 修改主题或布局

- 编辑 `.themes/classic/source/` 下的模板
- 布局: `_layouts/default.html`, `_layouts/post.html`, `_layouts/page.html`
- 导航、页脚等: `_includes/` 中的对应片段
- 自定义覆盖: `_includes/custom/` 目录

### 修改样式

- 主样式表: `stylesheets/screen.css`

### 添加博客文章

- 在 `blog/` 下按 Octopress 约定创建文章文件
- 或通过 `rake new_post["文章标题"]` 生成新文章

### 修改站点信息

- 作者、标题、社交链接等在 `_includes/` 或布局模板中配置
- Gravatar 头像通过 `javascripts/md5.js` 与邮箱生成

---

## AI 助手注意事项

1. **静态生成**：根目录的 `index.html` 等多为 `rake generate` 生成，直接改可能被覆盖；主题和内容应改 `.themes/` 或源文件。
2. **路径**：资源路径以 `/` 开头（如 `/atom.xml`、`/stylesheets/screen.css`），部署时需保证根路径正确。
3. **兼容性**：包含 IE9 的 html5shiv 处理，修改 HTML 结构时注意兼容。
4. **语言**：项目包含中英文内容，保持现有混用风格即可。

---

*AGENTS.md 遵循 [agents.md 标准](https://agentsmd.io/)，供 Cursor、GitHub Copilot 等 AI 编程工具自动读取使用。*
