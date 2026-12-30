---
title: Python泛型编程
description: Python泛型编程，涉及基本语法、泛型约束、泛型可变性(协变逆变和不变)、其他重要的泛型能力
tags: ["泛型", "Python"]
date: 2026-12-30
---

# Python泛型编程

> [!TIP] 🤣*知识债清偿计划* -- 2026-12

> [!NOTE]
> 语言版本: [Python 3.15.x](https://docs.python.org/3.15/)

> Playground: [Online Python](https://www.online-python.com/) (3.12)

2015年，Python 3.5正式引入泛型编程(参考[PEP 484](https://peps.python.org/pep-0484/))，此后历经多次演进，大致进展如下。

| Python 版本 | 主要升级 | 示例 / 影响 | 相关 PEP |
|---|---|---|---|
| 3.5 | 引入类型提示基础设施，包括 `TypeVar`、`Generic`，可以定义泛型函数和泛型类。 | `T = TypeVar("T")`；`class Box(Generic[T]): ...` | PEP 484 |
| 3.6 | 支持变量注解，为变量和属性添加类型标注；不是泛型语法本身，但可用于泛型类成员。 | `value: T` | PEP 526 |
| 3.7 | 改进 `typing` 和泛型的底层实现；支持 `from __future__ import annotations` 延迟处理注解。 | 减少前向引用、循环导入场景中的注解麻烦。 | PEP 560、PEP 563 |
| 3.8 | `Protocol` 带来结构化子类型；`TypedDict`、`Literal` 等扩展类型表达能力。 | 可描述“满足某接口”的类型，以及固定键集合的字典。 | PEP 544、PEP 589、PEP 586 |
| 3.9 | 内置容器和标准库集合可直接作为泛型使用。 | `list[int]`、`dict[str, int]`，通常不必再写 `typing.List`、`typing.Dict`。 | PEP 585 |
| 3.10 | 简化的联合类型语法`X \| Y`；加入 `ParamSpec` / `Concatenate`，可更准确地描述转发参数的泛型函数和装饰器。 | `str \| None`；`Callable[P, R]` | PEP 604、PEP 612 |
| 3.11 | 加入可变泛型参数 `TypeVarTuple`，可表示类型参数数量可变的泛型；另有 `Self` 等类型表达能力增强。 | 适用于表达数组维度、张量形状等。 | PEP 646、PEP 673 |
| 3.12 | 引入新的类型参数语法、泛型类/函数的简洁声明和 `type` 类型别名语句。 | `def identity[T](x: T) -> T: ...`；`class Box[T]: ...`；`type Pair[T] = tuple[T, T]` | PEP 695 |
| 3.13 | 类型参数可设置默认值，包括 `TypeVar`、`ParamSpec`、`TypeVarTuple`。 | 可省略有默认值的类型参数，降低泛型 API 使用时的冗长程度。 | PEP 696 |
| 3.14 | 注解采用新的延迟求值机制，改变注解在运行时的求值与读取方式；不是新的泛型声明语法。 | 对运行时检查注解、反射和框架读取注解的代码可能有影响。 | PEP 649 |
| 3.15 | 新增 `TypeForm`，用于表示“类型表达式本身”的类型；不属于泛型参数语法的重大改版。 | 可用于描述接收类型对象并据此返回相应值的泛型 API。 | PEP 747 |

文章关注3.12+的简洁语法，不再记录`T = TypeVar("T")`/`class Box(Generic[T])`形式的冗长写法。

## 基本语法

本节简要介绍泛型基本使用。

### 泛型函数、泛型类和泛型类型别名

参考文档: [Python Language Reference / 8. Compound statements / 8.10. Type parameter lists](https://docs.python.org/3.15/reference/compound_stmts.html#type-parameter-lists)

```python
## ==========[泛型函数]==========
# 定义泛型函数
def first[T](items: list[T]) -> T:
    return items[0]
# 调用泛型函数
print(first([1, 2, 3]))
print(first(["a", "b", "c"]))

## ==========[泛型类]==========
# 定义泛型类
class Box[T]:
    def __init__(self, content: T):
        self.content = content
    def get(self) -> T:
        return self.content
## 实例化对象(可以指定类型参数)
b1 = Box(1)
b2 = Box[str]("a")

## ==========[泛型类型别名]==========
# 定义泛型类型别名
type Option[T] = tuple[bool, T | None]
# 定义处理函数
def try_read[T](o: Option[T]) -> None:
    (flag, value) = o
    if not flag:
        print("value is None")
    else:
        print(f"value = {value}")
# 实例化对象并声明类型
o1: Option[int] = (True, 123)
# 使用对象
try_read(o1)
# 不声明类型也可以直接使用，因为实际上是类型兼容的
o2 = (True, "abc")
try_read(o2)
```

## 泛型约束

默认情况下，泛型参数`T`可以是任何类型，通过约束来缩小范围。

> [!NOTE] F-Bounded
> Python具备*F-有界约束*实现能力，相关概念及实现请参考文章[F-Bounded Polymorphism](./f-bounded.md)中的相关内容。

> [!IMPORTANT]
> 泛型自引用能力的存在实际上简化了相关场景。

### 类型上界

使用`T: BaseType`限制`T`必须是`BaseType`或者其子类。

```python
class Animal:
    def speak(self) -> str:
        return "..."

class Dog(Animal):
    def speak(self) -> str:
        return "Woof!"

# T 必须是 Animal 或其子类
def make_sound[T: Animal](animal: T) -> str:
    return animal.speak()  # 类型安全，因为确定有 speak 方法

make_sound(Dog())          # 合法
# make_sound("Cat")        # 静态检查报错：str 不是 Animal 的子类
```

### 限定类型集合

使用`T: (TypeA, TypeB)`限制`T`只能是列出的几种具体类型之一（**不能是**它们的子类或联合类型）。

```python
# T 只能是 int 或 str
def concat_or_add[T: (int, str)](a: T, b: T) -> T:
    return a + b

concat_or_add(1, 2)        # 返回 int
concat_or_add("a", "b")    # 返回 str
# concat_or_add(1, "b")    # 报错：a 和 b 必须是同一种类型
# concat_or_add(1.5, 2.5)  # 报错：float 不在约束列表中
```

## 泛型可变性

可变性描述了当类型`Sub`是`Base`的子类型时，泛型容器`Container[Sub]`与`Container[Base]`之间的子类型关系。\
在3.12及后续版本，可变性**自动推断**；在旧版本中则需手动在`TypeVar`中指定`covariant=True`或`contravariant=True`。\
自动推断的原理是根据类型参数`T`的使用位置(属性、方法参数、返回值)根据*生产者/消费者*原则来自动判断其可变性。

仅作为输出(协变位置)时推断为协变(Covariant)，例如类型参数只出现在方法的*返回值*或*只读属性*(`@property`)。\
仅作为输入(逆变位置)时推断为逆变(Contravariant)，例如类型参数只出现在方法的*参数*中。\
既作为输入又作为输出时推断为不变(Invariant)，例如有方法接收`T`作为参数，也有方法(也可能是同个方法)返回`T`，或者存在普通属性(可读可写)`self.x: T`。

部分内置*容器*体现可变性，但这些内置容器的可变性不是自动推断的，是预先定义过的。\
`list[T]`/`dict[K, V]`/`set[T]`支持读写操作，体现不变性。\
`tuple[T,...]`/`Sequence[T]`/`Iterable[T]`只支持读操作，体现协变性。\
`Callable[[Arg], Ret]`参数类型`Arg`体现逆变性，返回值类型`Ret`体现协变性。

```python
class Animal: pass
class Dog(Animal): pass

# 1. T只出现在返回值中，自动推断为协变
class ReadOnlyBox[T]:
    def __init__(self, item: T) -> None:
        # 内部私有存储，外部不可直接修改
        self._item = item  
    # 仅输出
    def get(self) -> T:
        return self._item

# 2. T只出现在方法参数中，自动推断为逆变
class Sink[T]:
    # 仅输入
    def put(self, item: T) -> None:
        pass

# 3. T既出现在参数，又出现在返回值（或有公开可变属性），自动推断为不变
class MutableBox[T]:
    def __init__(self, item: T) -> None:
        # 公开属性既能读又能写 -> 强制不变
        self.item: T = item
```

> 关于`__init__(self, item: T)`/`__new__`，在推断时被刻意豁免，此处参数默认视为协变位，因为该方法只是在构造新实例时调用，但要注意方法内部的使用方式。

> [!TIP]
> 传统方式关于泛型和可变性的定义方式

```python
from typing import TypeVar, Generic
# 手动声明协变性
T_co = TypeVar("T_co", covariant=True)

class ReadOnlyBox(Generic[T_co]):
    def __init__(self, item: T_co) -> None:
        self._item = item

    def get(self) -> T_co:
        return self._item

    # 如果在协变类里写接收`T_co`的公开方法，类型检查器会在此处报错
    def set(self, item: T_co) -> None:
        pass
```

## 其他泛型能力

### 泛型默认值

> [!NOTE]
> Python 3.13+新增，参考[PEP 696 – Type Defaults for Type Parameters](https://peps.python.org/pep-0696/)。

允许为泛型参数指定默认值。

```python
from dataclasses import dataclass

@dataclass
class Option[T = None]:
    flag: bool = False
    value: T | None = None

o1 = Option()
o2 = Option(flag=True, value="abc")
```

### 可变泛型类型参数

用于处理任意长度、不同类型的元组或者张量。

```python
# `*Ts`声明可变类型参数
def prepend[T, *Ts](first: T, rest: tuple[*Ts]) -> tuple[T, *Ts]:
    return (first, *rest)

# res 类型被精确推断为 tuple[str, int, bool]
res = prepend("start", (1, True))
```

### 参数规格说明

专用于装饰器，能够在不丢失原函数参数签名（参数名、类型、默认值）的前提下转发调用。

```python
from collections.abc import Callable
import time

# **P 捕获原函数的所有参数，R 捕获返回值
def timer[**P, R](func: Callable[P, R]) -> Callable[P, R]:
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        start = time.time()
        result = func(*args, **kwargs)
        print(f"Elapsed: {time.time() - start:.4f}s")
        return result
    return wrapper

@timer
def greet(name: str, age: int = 18) -> str:
    return f"{name} is {age}"

greet("Alice", age=25)  # IDE能提示 name 和 age 的类型与默认值
# greet(123)            # 能捕获参数类型错误
```

### 泛型与协议结合(结构化子类型/鸭子类型)

`Protocol`允许只要对象实现了指定的方法或属性，就满足泛型约束，无需继承。

```python
from typing import Protocol

# 定义可比较协议
class Comparable(Protocol):
    def __lt__(self, other: object) -> bool: ...

# 任何实现了 __lt__ 的类型都可以传入，无需显式继承Comparable
def find_min[T: Comparable](items: list[T]) -> T:
    smallest = items[0]
    for item in items[1:]:
        if item < smallest:
            smallest = item
    return smallest

find_min([3, 1, 2])          # int 实现了 __lt__
find_min(["c", "a", "b"])    # str 实现了 __lt__
```

### 泛型自引用

在链式调用或返回自身实例的类方法中，避免硬编码类名（防止子类继承时返回父类类型）。

```python
from typing import Self

class Builder:
    def set_name(self, name: str) -> Self:
        self.name = name
        return self

class SubBuilder(Builder):
    def set_extra(self) -> Self:
        return self

# 链式调用时，SubBuilder().set_name("x") 返回的依然是 SubBuilder 而非 Builder
sb = SubBuilder().set_name("test").set_extra()
```

> [!IMPORTANT]
> 泛型自引用能力的存在实际上简化F-有界约束的相关场景，已在专题文章中介绍。
