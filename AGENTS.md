# 博客维护约定

- GitHub Pages 使用 Jekyll 构建。文章统一放在 `_posts/`，图片放在 `source/`。保持现有一级目录，勿新增草稿、分类或搜索目录。
- 新文章文件名使用 `YYYY-MM-DD-unique-slug.markdown`，英文小写短横线分词。全站 slug 唯一，检查同名文件、大小写和保留路径（如 archive、about、index）。保留历史文件名及 `/:title:output_ext`，不要随标题或分类改网址。
- 每篇文章使用 `layout: post`，写清标题、带时区的日期、独立摘要和标签。只选一个分类，金融研究用 research，技术笔记用 technology，读书、社会及个人随笔用 essays。转载保留真实署名和来源，不推断作者。
- 首页精选由 `featured: true` 控制，通常保留三篇。最近十篇和归档自动生成。搜索直接读取归档的标题、标签、网址和摘要。
- 页头的验证、统计、广告代码及域名、RSS、爬虫配置需保留。避免提交个人隐私、密钥和未公开材料。

## 文章头示例

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-22 10:00:00 +0800
categories: technology
tags: [Python, 数据处理]
description: "用一两句话说明文章解决的问题及关键方法。"
---
```

## 发布检查

构建后对照文章数检查归档中的唯一链接及 sitemap.xml，确认三个分类锚点、移动端导航、搜索与关闭操作，抽查 /python 和 /python.html 对应同一篇文章且只有一个规范网址。保留正文、图片链接和原始发布日期。
