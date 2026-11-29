# 张国盛的博客

Hugo 静态站点，部署在 GitHub Pages：<https://zgs12.github.io/blog/>

## 写一篇新文章

```bash
# 方式一：用 archetype 生成（frontmatter 四个字段自动带好）
hugo new content/posts/我的新文章.md

# 方式二：直接复制一篇现有文章改
cp content/posts/hello-world.md content/posts/我的新文章.md
```

frontmatter 固定四个字段：

```yaml
---
title: "文章标题"
date: 2026-11-29T10:30:00+08:00
tags: ["前端", "Vue"]
author: "张国盛"
---
```

## 发布流程

1. 新文章放进 `content/posts/`
2. 推送分支并提交 PR
3. PR 合并进 `main`
4. GitHub Actions 自动跑 `.github/workflows/hugo.yml`，构建 + 部署到 Pages

## 本地预览

```bash
hugo server -D
# 打开 http://localhost:1313/blog/
```

> 本机没装全局 hugo 时，用 `C:/Users/Administrator/AppData/Local/hermes/profiles/tech_blog_publisher/tools/hugo/hugo.exe`（Hugo 0.170.1 extended）代替上面的 `hugo`。

## 目录

```
content/posts/     文章（Markdown）
layouts/           模板
static/css/        样式
hugo.toml          站点配置
.github/workflows/ 自动部署
```
