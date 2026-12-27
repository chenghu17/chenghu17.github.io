---
title: "新博客上线：欢迎来到 Chan's Blog"
date: 2026-12-27T10:00:00+08:00
draft: false
summary: "博客从 Hexo 迁移到 Hugo + PaperMod，重新开始更新。本文介绍新站点的功能以及如何写文章。"
description: "博客重新上线，介绍新站点的功能和写作方式。"
tags: ["随笔", "博客"]
categories: ["随笔"]
ShowToc: true
TocOpen: true
---

欢迎！这个博客现在由 **Hugo + PaperMod** 驱动，风格类似 [Lilian Weng 的个人主页](https://lilianweng.github.io/)。

旧站（2018–2019 年，Hexo + NexT）的文章仍然保留在仓库的 Git 历史中；新站会记录接下来的学习与思考。

## 新站点有哪些功能

- **站内搜索**：点击顶部「搜索」，支持模糊匹配标题、标签和正文
- **归档 / 标签**：按时间或主题浏览全部文章
- **暗黑模式**：右上角一键切换，默认跟随系统
- **数学公式**：在 front matter 中设置 `math: true` 即可用 LaTeX 写公式
- **代码高亮**：支持复制按钮和常见语言
- **RSS 订阅**：`/index.xml`

## 如何写一篇新文章

在本地运行：

```bash
hugo new content posts/my-new-post.md
```

然后编辑生成的 Markdown 文件，完成后把 `draft` 改为 `false`，提交并推送即可自动部署。

## 本地预览

```bash
hugo server -D
```

打开 <http://localhost:1313> 即可预览。改完文章后，执行：

```bash
git add .
git commit -m "post: 新文章标题"
git push
```

GitHub Actions 会自动构建并发布到 <https://chenghu17.github.io/>。
