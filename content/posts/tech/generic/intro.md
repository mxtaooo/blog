---
title: 编程语言中的泛型
tags: ["泛型"]
date: 2026-12-07
modified: 2027-01-02 15:00:00
---

> [!TIP] 🤣*知识债清偿计划* -- 2026-12

泛型([Generic programming](https://en.wikipedia.org/wiki/Generic_programming))/参数多态([Parametric polymorphism](https://en.wikipedia.org/wiki/Parametric_polymorphism))是极其重要的语言功能，在各种项目、工具、框架中有非常广泛的应用。\
本系列关注泛型编程的应用，探讨多种编程语言，由浅入深介绍其能力和限制，给出相关示例来演示实际应用。\
主要涉及的内容包含基本语法、泛型可变性(协变、逆变和不变)、泛型约束(上界和下界)、高阶泛型等。

演示代码语言/平台采用*当前*最新LTS或主流支持版本，计划整理以下几种语言类型的泛型编程相关内容。
+ [x] [C#](./csharp.md) (2025-05初稿 2026-12修订)
+ [x] [F#](./fsharp.md) (2026-12)
+ [x] [Java](./java.md) (2026-12)
+ [x] [Scala](./scala.md) (2026-12)
+ [x] [Python](./python.md) (2026-12)
+ [ ] TypeScript

某些特定内容以专题形式记录，规划以下主题。
+ [x] [F-有界多态 / F-Bounded Polymorphism](./f-bounded.md) (2026-12)
+ [x] [高阶类型 / Higher-Kinded Type](./higher-kinded-type.md) (2020-05)
+ [ ] 高阶秩类型 / Higher-Ranked Type
+ [x] [可变性 / Variance](./variance.md) (2027-01)
