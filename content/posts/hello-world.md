---
title: "你好，世界"
date: 2026-11-29T10:30:00+08:00
tags: ["博客", "Hugo"]
author: "张国盛"
---

这是这个博客的第一篇文章，用来验证整条发布链路：Markdown → PR → 合并 main → GitHub Pages 自动部署。

## 写了什么

站点用 [Hugo](https://gohugo.io) 生成，托管在 GitHub Pages 上。文章都是普通 Markdown，放在 `content/posts/` 下，frontmatter 只有四个字段：

```yaml
---
title: "文章标题"
date: 2026-11-29T10:30:00+08:00
tags: ["标签一", "标签二"]
author: "张国盛"
---
```

> 想发新文章，就复制上面的头信息，粘到新文件顶部，然后往 `content/posts/` 里一放。

## 代码块长这样

```js
// 前端常见的取值小技巧
const rows = list.filter(Boolean).map(({ id, name }) => ({ id, name }));
console.log(rows);
```

就这样，后面慢慢往里填内容～
