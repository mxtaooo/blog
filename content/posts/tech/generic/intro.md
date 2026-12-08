---
title: 编程语言中的泛型
tags: ["泛型"]
date: 2026-12-07
modified: 2026-12-08 14:00:00
draft: true
---

泛型([Generic programming](https://en.wikipedia.org/wiki/Generic_programming))/参数多态([Parametric polymorphism](https://en.wikipedia.org/wiki/Parametric_polymorphism))是极其重要的语言功能，在各种项目、工具、框架中有非常广泛的应用。\
本系列关注泛型编程的应用，探讨多种编程语言，由浅入深介绍其能力和限制，给出相关示例来演示实际应用。\
主要涉及的内容包含基本语法、泛型可变性(协变、逆变和不变)、泛型约束(上界和下界)、高阶泛型等。

演示代码语言/平台采用*当前*最新LTS或主流支持版本，计划整理以下几种语言类型的泛型编程相关内容。
+ [x] [C#](./csharp.md) (2025-05初稿 2026-12修订)
+ [x] [F#](./fsharp.md) (2026-12)
+ [ ] Java
+ [ ] Scala
+ [ ] Python
+ [ ] TypeScript

某些特定内容以专题形式记录，当前涉及以下话题。
+ [ ] F-Bound
+ [ ] HKT
+ [ ] HRT

[奇异重现模板模式](https://zh.wikipedia.org/wiki/%E5%A5%87%E5%BC%82%E9%87%8D%E7%8E%B0%E6%A8%A1%E6%9D%BF%E6%A8%A1%E5%BC%8F)
[Curiously recurring template pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern)
[Bounded quantification - F-bounded quantification](https://en.wikipedia.org/wiki/Bounded_quantification#F-bounded_quantification)

[写了几年 Go 泛型，你真正用过“泛型自引用”吗？](https://tech1024.com/original/5182)
[F-Bounded Polymorphism](https://iota.huohuo.moe/FBoundedPoly.html)
[F-bounded Polymorphism](https://web.archive.org/web/20220810044654/https://blog.lishunyang.com/2020/09/f-bounded-polymorphism.html)

