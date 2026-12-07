---
title: 博客站主题模板迁移
description: 站点主题由Stack迁移到PaperMod
tags: ["Hugo"]
date: 2026-12-04
modified: 2026-12-05 14:00:00
---

2025年初决定恢复个人博客站，记录整理过的知识内容，将散落在各个平台的内容整合起来。站点自身需求只是文本内容记录，必须支持公式和图表。由于许多年前[Hexo](https://hexo.io/zh-cn/)生成的站点早已下线，只剩仓库归档，且已丢失原始文章，只能从归档中找回文章内容；后期整理的大部分还能找回原始文章。本次决定尝试新的构架工具，经过简单调研，考虑到框架性能、流行程度、自动化支持、跨平台友好性、依赖复杂度、上手难度等多个维度，最终选用[Hugo](https://gohugo.io/)作为站点生成工具。

博客站原主题是[Jimmy](https://cai.im/)开发的[Stack](https://github.com/CaiJimmy/hugo-theme-stack)，做出选择的主要动机是主题原生支持公式和图表，此外看起来也足够“现代”。使用大概两年时间，最终感觉主题还是不太合适。基本不会设置好看的文章封面，评论支持也只是存在，实际上并没有真实应用。此外个人更倾向“素净”风格的页面，这种浮动卡片式站点逐渐不再合胃口。
而近期，框架新版本已升级至0.171.0+，遇见主题正在使用的过时配置项已视为错误，站点构建失败。因此决定于近期推动项目升级。

简单看过官方主题列表，只关注排名相对靠前的简约风格主题，最终选择[PaperMod](https://github.com/adityatelange/hugo-PaperMod)。

升级整体还算平滑，其中整体配置`hugo.yaml`是不可避免的工作，此外还有以下工作，此处只作简要记录。
1. 数学公式支持
  + 1. `layouts/partials/math.html`: 在其中写入公式渲染必要的三方库([KaTeX](https://katex.org))和相关代码。
  + 2. `layouts/partials/extend_head.html`: 新增为文章页面引入数学公式渲染的相关资源，可以通过页面变量控制是否启用。
2. Mermaid图表支持
  + 1. `layouts/_markup/render-codeblock-mermaid.html`: 将特定类型代码块保持原文。
  + 2. `layouts/partials/extend_head.html`: 新增为文章页面引入图表渲染的相关资源，可以通过页面变量控制是否启用。
3. 评论支持
  + 1. `layouts/partials/comments.html`: 配置giscus生成的资源代码片段。
4. 同时支持根路径(`https://blog.mxtao.top/`)及子路径(`https://mxtaooo.github.io/blog/`)模式
5. 支持提示/警告块
  + 1. `layouts/_markup/render-blockquote.html`: 支持常规块和提示/警告块。
  + 2. `i18n/zh.yaml`: 自定义提示名称。

> 注: 按照官方文档等相关要求，图表支持的相关资源应当放入footer中延迟加载，但实际上PaperMod主题对于footer部分是`partialCached`方式渲染，这会导致页面变量无法正确读取，因此放入header资源中。可能存在的风险是mermaid资源提前加载完成，未能正确触发文章内容中的图表代码块渲染。
