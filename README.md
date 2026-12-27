# Chan's Blog（Hugo + PaperMod）

个人博客新站，风格参考 [Lilian Weng 的个人主页](https://lilianweng.github.io/)（同样是 Hugo + PaperMod 主题），从 2018–2019 年的旧 Hexo 站点迁移而来。

- 线上地址：<https://chenghu17.github.io/>
- 仓库：<https://github.com/chenghu17/chenghu17.github.io>
- 主要特性：站内搜索、归档、标签、深色模式、RSS、LaTeX 数学公式（MathJax）、代码高亮与复制、响应式布局

---

## 你需要做的 3 件事

1. **推送代码到 GitHub**

   ```bash
   git push origin master
   ```

   首次推送会要求登录 GitHub。本次提交是在旧仓库 `master` 历史之上新增的，不需要 force push，旧站内容仍保留在 Git 历史里。

2. **把 GitHub Pages 的部署方式切换为 GitHub Actions**

   打开仓库 `Settings` → `Pages` → `Build and deployment`：
   - **Source** 选择 **GitHub Actions**（原来是从分支部署，必须手动切换一次）
   - **Custom domain** 如果还显示 `mrhu.vip`，点击右侧 **Remove** 清空（否则 `chenghu17.github.io` 会继续跳转到已停用的旧域名）
   - 勾选 **Enforce HTTPS**

   推送后 Action 会自动运行；如果它先跑失败了，切换完 Source 后在 Actions 页面点 **Re-run jobs** 即可。

3. **等部署完成，检查并修改个人信息**

   访问 <https://chenghu17.github.io/>。目前站点里填的是旧站的信息（Cheng Hu、`mrhu666@163.com`、`chenghu17`），如需调整，修改：

   - `hugo.yaml`：站点标题、简介、首页自我介绍（`homeInfoParams`）、社交链接（`socialIcons`）
   - `content/about.md`：关于页
   - `static/` 下的图标可按需替换

---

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
git push              # 推送后自动部署到 chenghu17.github.io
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

可参考示例文章 `content/posts/math-and-code-demo.md`。

## 目录结构

```text
.
├── hugo.yaml                         # 站点与主题配置
├── content/
│   ├── about.md                      # 关于页
│   ├── archives.md                   # 归档页
│   ├── search.md                     # 搜索页
│   └── posts/                        # 博客文章（Markdown）
├── archetypes/posts.md               # hugo new 生成文章的模板
├── layouts/_partials/
│   ├── extend_head.html              # 自定义 <head>（按需加载 MathJax）
│   └── math.html                     # MathJax 配置
├── static/
│   └── favicon* / apple-touch-icon.png
├── themes/PaperMod                   # 主题（git submodule）
└── .github/workflows/deploy.yml      # GitHub Actions 自动部署
```

## 旧 Hexo 站点

- 迁移前的完整历史已打上 tag **`legacy-hexo`**：GitHub 仓库页面切换 Tag 即可浏览旧站源码；本地可 `git checkout legacy-hexo` 查看，再 `git checkout master` 切回。
- 旧站共有 **280 篇文章**，仓库里只有 Hexo 渲染后的 HTML，没有 Markdown 源文件。处理方式：
  1. 作为归档保留，不迁移；
  2. 挑重要文章，打开旧页面复制正文，新建 Markdown 粘贴即可；
  3. 如需保留旧链接（如 `/2018/05/17/DecisionTree/`），可在文章 front matter 里加 `aliases: ["/2018/05/17/DecisionTree/"]`；
  4. 如想全部迁移或把旧站挂到子域名长期保留，可以再让我帮忙批量转换 / 配置。
- 想临时恢复旧站：把 Pages 的 Source 改回 `Deploy from a branch`，选择 `legacy-hexo` 的根目录（会影响新站，不推荐）。

## 常用配置位置

| 想修改 | 位置 |
| --- | --- |
| 站点标题 / 简介 / 作者 | `hugo.yaml` → `title`、`params.description`、`params.author` |
| 首页自我介绍 | `hugo.yaml` → `params.homeInfoParams` |
| GitHub / 邮箱 / 知乎等社交图标 | `hugo.yaml` → `params.socialIcons`（可用名称见主题 Wiki Icons） |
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

- **Actions 报错 `Get Pages site failed` / 部署失败**：Pages 的 Source 还没有切到 GitHub Actions，见上面第 2 步。
- **搜索没有结果**：确认文章没有设置 `searchHidden: true`，且构建产物里有 `index.json`（本仓库已配置好）。
- **想加评论 / 访问统计**：PaperMod 支持 Giscus、Google Analytics 等，可在主题 Wiki 或 `hugo.yaml` 中按需开启。
- **修改了 Hugo 版本**：同时更新 `.github/workflows/deploy.yml` 里的 `HUGO_VERSION`，且需 ≥ 主题要求的 0.158.0。
