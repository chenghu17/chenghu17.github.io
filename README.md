# Chan's Blog（Hugo + PaperMod）

胡先生的个人博客：分享生活的点滴，记录技术的成长。本来无一物，何处惹尘 AI。

- 线上地址：<https://chenghu17.github.io/>
- 仓库：<https://github.com/chenghu17/chenghu17.github.io>
- 主要特性：站内搜索、归档、标签、深色模式、RSS、LaTeX 数学公式（MathJax）、代码高亮与复制、响应式布局

## 目录结构

```text
.
├── hugo.yaml                         # 站点与主题配置
├── content/
│   ├── about.md                      # 关于页
│   ├── archives.md                   # 归档页
│   ├── search.md                     # 搜索页
│   └── posts/
│       └── leetcode-summary.md       # LeetCode 刷题总结（AI 辅助整理）
├── assets/css/custom.css             # 字体与正文排版优化
├── archetypes/posts.md               # hugo new 生成文章的模板
├── layouts/_partials/
│   ├── extend_head.html              # 自定义 <head>（按需加载 MathJax）
│   └── math.html                     # MathJax 配置
├── static/
│   └── favicon* / apple-touch-icon.png
├── themes/PaperMod                   # 主题（git submodule）
└── .github/workflows/deploy.yml      # GitHub Actions 自动部署
```

## 旧站文章去向

旧站（2018–2019，Hexo + NexT）的 280 篇文章已转换为 Markdown 并移出本仓库，统一存放在本地目录，方便后续整理：

- `/Users/rosythee/ai_space/leetcode/`：243 篇 LeetCode 题解
- `/Users/rosythee/ai_space/notes/`：37 篇其他旧笔记（机器学习、推荐系统、Python、面试题等）
- 旧站原始 HTML 完整保留在本仓库的 `legacy-hexo` 分支/tag，以及 Git 历史中
- `content/posts/` 目前只保留一篇由 AI 根据旧题解汇总整理的 [`leetcode-summary.md`](content/posts/leetcode-summary.md)，文中已标注由 AI 辅助生成
- 旧站原有链接（如 `/2018/05/17/DecisionTree/`）随文章移出博客后不再发布；如需恢复某篇，把对应 Markdown 放回 `content/posts/` 即可（原 `url` 字段会保留旧路径）

## 字体与排版

默认主题正文为 18px、文章内二级/三级标题偏大，中文长文阅读密度较高。项目通过 `assets/css/custom.css` 覆盖了默认样式：

- 正文 16px、行高 1.7–1.75，更适合中文阅读
- 系统中英文字体栈：`-apple-system` + `PingFang SC` / `Hiragino Sans GB` / `Microsoft YaHei` / `Noto Sans CJK SC`
- 文章内标题收敛为 28 / 24 / 18px，与列表页密度更一致
- 代码使用系统等宽字体栈（SF Mono / Menlo / Consolas）

修改 `assets/css/custom.css` 后重新构建即可生效。

## 本地开发

需要 **Hugo Extended ≥ 0.158**（当前使用 0.165.0，本机已通过 Homebrew 安装）。

```bash
# 本地预览（包含草稿），默认 http://localhost:1313
hugo server -D

# 生成静态站点到 public/
hugo --gc --minify
```

> 从别处重新 clone 本仓库时，记得拉取主题子模块：
> `git clone --recursive <repo>`，或 `git submodule update --init --recursive`

## 写一篇新文章

```bash
hugo new content posts/my-new-post.md
```

会生成带 front matter 的 Markdown 文件：

```yaml
---
title: "My New Post"
date: 2026-12-27T10:00:00+08:00
draft: true          # 确认发布后改为 false
summary: ""          # 首页列表摘要，建议填写
description: ""
tags: ["随笔"]
categories: ["随笔"]
math: false          # 需要 LaTeX 公式时改为 true
ShowToc: true
TocOpen: false
---
```

写完后：

```bash
hugo server -D        # 本地检查
git add .
git commit -m "post: 新文章标题"
git push              # 推送后由 GitHub Actions 自动部署到 chenghu17.github.io
```

- 图片放到 `static/images/`，文章中用 `![说明](/images/xxx.png)` 引用
- 草稿（`draft: true`）不会被发布，但本地 `hugo server -D` 可见

## 数学公式

在文章 front matter 里加 `math: true`，即可写行内公式 `$...$` 和独立公式 `$$...$$`（MathJax，仅对开启公式的文章加载）：

```markdown
---
title: "数学示例"
date: 2026-12-27
draft: false
math: true
---

行内公式：$f(x) = \frac{1}{1 + e^{-x}}$

$$
\mathcal{L}(\theta) = -\frac{1}{N}\sum_{i=1}^{N}\left[y_i\log\hat{y}_i + (1-y_i)\log(1-\hat{y}_i)\right]
$$
```

## 常用配置位置

| 想修改 | 位置 |
| --- | --- |
| 站点标题 / 简介 / 作者 | `hugo.yaml` → `title`、`params.description`、`params.author` |
| 首页自我介绍 | `hugo.yaml` → `params.homeInfoParams` |
| GitHub / 邮箱等社交图标 | `hugo.yaml` → `params.socialIcons`（可用名称见主题 Wiki Icons） |
| 每页文章数量 | `hugo.yaml` → `pagination.pagerSize` |
| 域名 | `hugo.yaml` 的 `baseURL` + 仓库 Pages 设置（当前为默认的 `chenghu17.github.io`） |
| 导航菜单 | `hugo.yaml` → `menu.main` |

## 更新主题

```bash
git -C themes/PaperMod pull origin master
git add themes/PaperMod
git commit -m "chore: update PaperMod theme"
git push
```

## 常见问题

- **部署失败 / `Get Pages site failed`**：确认 GitHub 仓库 `Settings → Pages → Source` 为 **GitHub Actions**
- **搜索没有结果**：确认文章没有设置 `searchHidden: true`，且构建产物里有 `index.json`（本仓库已配置好）
- **想加评论 / 访问统计**：PaperMod 支持 Giscus、Google Analytics 等，可在主题 Wiki 或 `hugo.yaml` 中按需开启
- **修改了 Hugo 版本**：同时更新 `.github/workflows/deploy.yml` 里的 `HUGO_VERSION`，且需 ≥ 主题要求的 0.158.0
