---
title: 泛型可变性
description: 从定义到应用，探讨泛型可变性(不变、协变、逆变)
tags: ["泛型", "可变性", "不变", "协变", "逆变"]
date: 2027-01-02
---

# 泛型可变性

泛型可变性(variance)是指编程语言的类型系统如何根据*类型参数的子类型关系*来推导*泛型类型的子类型关系*。\
例如存在普通类型`Base`/`Sub`和泛型类型`Box<T>`，已知`Sub`是`Base`的子类型，推断`Box<Sub>`与`Box<Base>`的子类型关系。\
存在以下情形。

| 可变性 | 类型关系 | 使用场景 | 应用实例 |
| - | - | - | - |
| 不变(invariance) | `Box<Sub>`与`Box<Base>`*无子类型关系* | *可读可写*的场景 | 可变集合(`List<T>`、`Set<T>`等) |
| 协变(covariance) | `Box<Sub>`是`Box<Base>`的子类型 | *只读不写*的场景 | 只读集合(`ReadOnlyList<T>`等)、返回值、生产者 |
| 逆变(cotravariance) | `Box<Base>`是`Box<Sub>`的子类型 | *只写(消费)不读*的场景 | 比较器(`Comparator<T>`)、回调函数、消费者 |

> [Covariance and contravariance (computer science)](https://en.wikipedia.org/wiki/Covariance_and_contravariance_(computer_science))

> 在范畴论的*Functoriality - 函子性*章节中简要提及*协变与逆变函子*等内容，从更抽象的角度探讨协变和逆变。

## 编程语言中的应用

关于可变性声明，有的语言是自动推导(例如Python)，有的是允许定义点声明(例如C#、Kotlin、Scala)，有些是调用点声明(例如Java、Kotlin)。\
此处简要介绍相关语法，详细内容参阅语言专题。

| 语言 | 协变 | 逆变 | 声明点 | 例子 | 备注 |
| - | - | - | - | - | - |
| [C#](./csharp.md) | `out T` | `in T` | 定义点 | `Func<in T, out R>` | 仅支持接口和委托、数组默认协变(从Java继承来的缺陷)、派生类重写的方法返回值支持协变 |
| [F#](./fsharp.md) | - | - | - | - | 原生不支持，可模拟实现部分能力 |
| [Java](./java.md) | `? extends T` | `? super T` | 调用点 | `Supplier<? extends T>`/`Consumer<? super T>` | 数组协变(历史遗留缺陷) |
| [Python](./python.md) | `T_co = TypeVar("T_co", covariant=True)` | `T_contra = TypeVar("T_contra", contravariant=True)` | 定义点 | - | 3.12+*自动推导*，不再显式声明 |
| [Scala](./scala.md) | `+T` | `-T` | 声明点 | `Function[-T, +R]` | 集合库大量应用 |
