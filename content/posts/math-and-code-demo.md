---
title: "数学公式与排版示例"
date: 2026-12-20T10:00:00+08:00
draft: false
summary: "演示如何在 Hugo 文章中写 LaTeX 数学公式、代码块、表格和图片。"
description: "Hugo + PaperMod 的数学公式与排版示例。"
tags: ["教程", "数学"]
categories: ["示例"]
math: true
ShowToc: true
TocOpen: true
---

这篇文章演示新博客支持的常见排版能力。写新文章时可以把它当作模板。

## 行内公式与独立公式

行内公式用 `$...$`，例如逻辑回归的 Sigmoid 函数 $f(x) = \frac{1}{1 + e^{-x}}$。

独立成行的公式用 `$$...$$`：

$$
\mathcal{L}(\theta) = -\frac{1}{N}\sum_{i=1}^{N}\left[y_i\log \hat{y}_i + (1-y_i)\log(1-\hat{y}_i)\right]
$$

多行对齐：

$$
\begin{aligned}
\nabla_\theta \mathcal{L}(\theta) &= \frac{1}{N}\sum_{i=1}^{N}(\hat{y}_i - y_i)x_i \\
\theta &\leftarrow \theta - \eta \nabla_\theta \mathcal{L}(\theta)
\end{aligned}
$$

> **注意**：只有设置了 `math: true` 的文章才会加载 MathJax，其他页面不受影响，加载更快。

## 代码块

```python
import numpy as np

def softmax(logits):
    exps = np.exp(logits - np.max(logits, axis=-1, keepdims=True))
    return exps / exps.sum(axis=-1, keepdims=True)
```

## 表格

| 功能 | 说明 |
| --- | --- |
| 站内搜索 | 顶部导航「搜索」 |
| 归档 | `/archives/` 按年月查看 |
| 标签 | `/tags/` 按主题查看 |
| RSS | `/index.xml` |

## 图片

把图片放到 `static/images/` 目录，然后在文章中引用：

```markdown
![图片说明](/images/your-image.png)
```
