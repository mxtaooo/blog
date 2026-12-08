---
title: F#泛型编程
description: F#泛型编程，涉及基本语法、泛型可变性(协变逆变和不变)、泛型约束(上界和下界)、高阶泛型
tags: ["泛型", "F#"]
date: 2026-12-07
modified: 2026-12-08 14:00:00
---

# F#泛型编程

> [!TIP] 待办清理(2026-12)

F#是.NET平台第一方函数式编程语言，其泛型能力及行为贯穿语言整体，本文倾向关注主要知识点。

> [!NOTE]
> 版本信息如下: \
> 语言: [F# 10](https://learn.microsoft.com/en-us/dotnet/fsharp/whats-new/fsharp-10) \
> 平台: [.NET 10 (LTS)](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-10/overview)
> > -- 2026-12修订

> [!NOTE]
> 版本信息如下: \
> 语言: [F# 8](https://learn.microsoft.com/en-us/dotnet/fsharp/whats-new/fsharp-8) \
> 平台: [.NET 8 (LTS)](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-8/overview)
> > -- 2025-06初稿

> 其他文档: \
> .NET支持策略: [.NET Support Policy](https://dotnet.microsoft.com/en-us/platform/support/policy) \
> C#/F#随.NET一同发布/更新

> [!NOTE] Online Playground
> + [TryFSharp](https://try.fsharp.org/)
> + [Fable REPL](https://fable.io/repl/)
> + ...
> > -- from [Use F# in the browser](https://fsharp.org/use/browser/)

## 基本语法

本节简要介绍泛型在F#中的基本使用。

> 官方文档:
> + [F# Language Reference](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/)
> + [Generics](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/generics/)
> ...

### 泛型函数、泛型记录和泛型的可区分联合

> 以下代码演示如何定义和使用泛型的函数、记录、可区分联合。其中后两者属于F#特色语言能力。 \
> 其相关文档如下:
> + [Records (F#)](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/records)
> + [Discriminated Unions](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/discriminated-unions)

```fsharp
// ==========[定义泛型]==========

// 定义泛型函数(实际存在自动泛化机制 不必显式声明类型参数)
let func (x: 'a) (y: 'b) = printf "%A %A" x y

// 定义泛型记录
type Record<'a, 'b> = {A: 'a; B: 'b}

// 定义泛型的可区分联合
type Union<'a, 'b> =
    | A of 'a // 匿名字段
    | B of b: 'b // 命名字段
    | AB of a: 'a * b: 'b // 多字段

// ==========[使用泛型]==========

// 调用泛型函数(由编译器自行推断即可 无需手动指定类型)
func 1 2.0  // 'a: int, 'b: float
func 'a' "b"// 'a: char, 'b: string

// 实例化泛型记录(无需带类型名`Record` 直接为字段赋值)
let r1 = {A=1; B=2.0}   // Record<int, float>
let r2 = {A='a'; B="b"} // Record<char, string>

// 实例化泛型的可区分联合(一般无需带类型名`Union` 直接声明用例标识符并为字段赋值即可)
let u1 = A(1) // 直接匿名赋值
let u2 = B(b=2.0) // 可匿名赋值也可具名赋值
let u3 = AB(a='a', b="B") // 可匿名赋值、具名赋值、混合赋值(匿名在前具名在后)
```

### 泛型接口、泛型类和泛型方法

> F#是支持与C#互操作的.NET平台语言，完整支持接口、抽象类、静态类及相关的泛型能力，但实践中更推荐函数式思想使用F#，此处面向对象的相关内容只做使用演示。

```fsharp
// ==========[接口]==========

// 定义泛型接口(F#接口不支持默认方法实现)
type IPrintable<'T> =
    abstract member Print: value: 'T -> unit

// 实现泛型接口
type Response<'T>(code: int, data: 'T, message: string) =
    member this.Print(): unit =
        printfn "%A %A %A" code data message
    // F#只支持显式接口实现
    interface IPrintable<'T> with
        member this.Print(value: 'T): unit = 
            printfn "ignore: %A" value
            this.Print()

// ==========[抽象类]==========

// 定义泛型抽象类
[<AbstractClass>]
type BasePrint<'T>(value: 'T) =
    abstract member Print: unit -> unit
    // 抽象类的成员方法可以有默认实现
    default this.Print() =
        printfn "%A" value

// 继承抽象类及(覆盖)实现抽象方法
type Print<'T>(x: 'T) =
    inherit BasePrint<'T>(x)
    override this.Print() = printf "%A" x
    member this.P() = printfn "%A" x

// ==========[类和方法]==========

// 定义泛型类和泛型方法
type Class<'a, 'b, 'c>(a: 'a, b: 'b) =
    let x = a
    let y = b
    member this.Method(z: 'c) = printf "%A %A %A" x y z

// 普通类中的泛型方法
type Class() = 
    member this.Method<'a, 'b>(x: 'a, y: 'b) = printfn "%A, %A" x y

// 实例化泛型类及方法调用
let c1 = Class<_, _, char>(1, 2.0)  // 编译器自动推断前两者，手动指定第三者(仍然可以指定为泛型，但指定为泛型时代码不可编译)
let c2 = Class<int, float, char>(1, 2.0) // 手动指定全部类型
let c3 = Class(1, 2.0)  // 编译器自动推断前两者，第三者保持为泛型，代码此时不可编译
c3.Method('c')  // 编译器可以推断第三者，代码此时可编译运行

// 实例化普通类并调用泛型方法
let c = Class()  // 正常实例化
c.Method(1, 2.0) // 编译器自动推断类型，正常调用即可
```

### 自动泛化

> 相关文档:
> + [Automatic Generalization](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/generics/automatic-generalization)

编译器对函数执行类型推断时，*尽可能*将参数类型确定为泛型，其整体表现*泛化*倾向。

```fsharp
// 定义函数 编译器推断其类型为 'a -> 'a -> 'a
let max a b = if a > b then a else b

// 以下调用合法
max 1 2 |> ignore
max 1.0 2.0 |> ignore
max "abc" "def" |> ignore

// 以下调用不合法
max 1 2.0 |> ignore
```

> 在以上代码中，最核心的原因是运算符`>`本身是泛型，其类型是`'a -> 'a -> bool`，进而函数整体被推断为泛型。在所有支持大于比较的类型上都可以执行该运算，因此整数、浮点数、甚至字符串调用都是合法的，但类型不一致时就不允许调用了。

> [!IMPORTANT]
> 并非所有运算符都是泛型。

### 静态解析类型参数

> 相关文档:
> + [Statically Resolved Type Parameters](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/generics/statically-resolved-type-parameters)
> + [Extension members for SRTP constraints](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/generics/extension-member-constraints)

SRTP是指在编译时执行类型替换，允许函数对没有共同接口或基类的不同类型调用同名成员或运算符。普通泛型在运行时存在，但SRTP仅在编译时存在，通过内联在调用处展开替换为具体类型的代码，无运行时开销(零成本抽象)。

| - | 普通泛型 | 静态解析类型参数 |
| - | - | - |
| 语法符号 | `'T`/`'a` | F#7.0之前只允许`^T`/`^a`，之后也允许`'T`/`'a` |
| 处理时机 | 编译时生成IL泛型，运行时有CLR实例化 | 纯编译期机制，程序集中不存在该类型参数 |
| 使用限制 | 用于类型定义(类、记录、可区分联合)、普通函数、方法等几乎所有地方 | 只能用于内联(`inline`)函数，不能用于方法定义 |
| 约束能力 | 仅支持名义约束(如继承某类、实现某接口等) | 支持**成员约束**(要求类型必须具备特定的静态方法、实例方法、属性或运算符) |
| 语言互操作 | 可以被C#/VB等其他语言正常识别和调用 | 必须内联，无法作为常规泛型暴露给其他语言 | 


```fsharp
// 定义内联函数，SRTP生效，函数签名如下
//  x: ^a -> y: ^b -> ^c
//    when ( ^a or  ^b) : (static member ( + ) : ^a * ^b -> ^c)
let inline add x y = x + y

// 完整定义方式如下，
let inline add<'a, 'b, 'c when ('a or 'b): (static member (+): 'a * 'b -> 'c)> (x: 'a) (y: 'b): 'c = 
    x + y

add 1 2 |> printfn "%d"
add 1.0 2.0 |> printfn "%f"

// ============

// 定义内联函数，明确成员约束
let inline print (x: 'T when 'T : (member Print: unit -> unit)) : unit =
    x.Print()

type A() =
    member this.Print(): unit = printfn "A"

type B() =
    member this.Print(): unit = printfn "B"

print(A())
print(B())
```

> [!NOTE] 自动泛化 vs 静态类型解析
> F#标准库(`FSharp.Core.Operators`)中，所有算术、位运算、数学函数及类型转换运算符均依赖*静态解析类型参数*定义，不加`inline`使用会触发默认类型回退(如回退为`int`或`float`)；所有结构化比较、判等及通用组合/管道运算符均依赖普通泛型定义，可以直接自动泛化。\
> 观察以下代码讨论的场景。

```fsharp
// `+`运算符自身是用`inline`和SRTP定义，核心要求是类型必须拥有静态的`op_Addition`成员

// 普通函数定义
// 没有声明内联，无法保留SRTP约束；当前无法自动泛化，必须确定类型，但也还没有信息，默认回退为`int`类型
let add x y = x + y

// 现在有信息，类型确定为`float`
add 1.0 2.0 |> printfn "%f"

// 函数类型已确定为`float -> float -> float`，不允许计算`int`
add 1 2 |> printfn "%d"
```

> 以上代码表现很像自动泛化失效，但实际是丢失SRTP约束信息导致的。

```fsharp
// 定义内联函数，明确成员约束
let inline print<'T when 'T : (member Print: unit -> unit)> (x: 'T) =
    x.Print()

// SRTP信息正常保留，函数定义合法
let inline p2 x = print x

// SRTP信息不保留，`x`类型确定为`obj`，但不满足成员约束，函数定义不合法
let p3 x = print x
```

> 以上代码演示SRTP必须在`inline`函数中生效。

## 泛型约束

> 官方文档:
> + [Constraints](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/generics/constraints)

F#具备种类丰富的泛型约束，此处对各种类型进行简要介绍。

| 约束 | 语法 | 简介 |
| :- | :- | :- |
| 类型约束 | `'T :> <interface/class>` | `'T`必须是实现某接口或继承自某个基类(可以是类自身) |
| 可空约束 | `'T : null` | `'T`必须支持`null`值，包含所有的.NET对象类型，但不包含F#的列表、元组、函数、类、记录、联合类型 |
| 非空约束 | `'T : not null` | `'T`必须不支持`null`值，包含所有`null`类型和表示值为`null`的类型，例如`Option`或使用`AllowNullLiteral`定义的类型。该约束允许值类型，因为值类型不会是`null` |
| 显式成员约束 | `'T/('T or 'U) : ([static] member <method/property> : <member-signature>)` | `'T`(或`'U`)必须具有指定签名的(静态)方法或属性 |
| 构造函数约束 | `'T : (new : unit -> 'T)` | `'T`必须有无参构造器 |
| 值类型约束 | `'T : struct` | `'T`必须是.NET值类型 |
| 引用类型约束 | `'T : not struct` | `'T`必须是.NET引用类型 |
| 枚举类型约束 | `'T : enum<underlying-type>` | `'T`必须是枚举类型，且底层实际类型也要匹配 |
| 委托约束 | `'T : delegate<tuple-parameter-type, return-type>` | `'T`必须是委托类型，且参数和返回值类型都要匹配 |
| 比较约束 | `'T : comparison` | `'T`必须支持比较。例如实现`IComparable`接口，元素支持比较的数组类型，`System.IntPtr`或`System.UIntPtr`类型。此外`'T`不允许有`NoComparison`特性。 |
| 相等约束 | `'T : equality` | `'T`必须支持相等性。任意没有`NoEquality`特性的类型都支持。 |
| 非托管约束 | `'T : unmanaged` | `'T`必须是非托管类型。非托管类型是某些基元类型（`sbyte`、`byte`、`char`、`nativeint`、`unativeint`、`float32`、`float`、`int16`、`uint16`、`int32`、`uint32`、`int64`、`uint64`或`decimal`）、枚举类型、`nativeptr<_>`或非泛型结构，其字段都是非托管类型。 |

```fsharp
// 类型约束
type Class<'T when 'T :> System.Exception> =
    class end

// 接口约束
type Class<'T when 'T :> System.IComparable> =
    class end

// 可空约束
type Class<'T when 'T : null> =
    class end

// 非空约束
type Class<'T when 'T : not null> =
    class end

// 成员约束：静态方法
type Class<'T when 'T : (static member Method1 : 'T -> int)> =
    class end

// 成员约束：实例方法
type Class<'T when 'T : (member Method1 : 'T -> int)> =
    class end

// 成员约束：属性
type Class<'T when 'T : (member Property1 : int)> =
    class end

// 无参构造器约束
type Class<'T when 'T : (new : unit -> 'T)>() =
    member val Field = new 'T()

// 引用类型约束
type Class<'T when 'T : not struct> =
    class end

// 枚举类型约束
type Class<'T when 'T : enum<uint32>> =
    class end

// 比较约束
type Class<'T when 'T : comparison> =
    class end

// 相等性约束
type Class<'T when 'T : equality> =
    class end

// 委托约束
type Class<'T when 'T : delegate<obj * System.EventArgs, unit>> =
    class end

// 非托管类型约束
type Class<'T when 'T : unmanaged> =
    class end

// 内联函数中的成员约束(SRTP场景)
let inline add(value1 : ^T when ^T : (static member (+) : ^T * ^T -> ^T), value2: ^T) =
    value1 + value2

// 内联函数中的成员约束(SRTP场景)
let inline heterogenousAdd(value1 : ^T when (^T or ^U) : (static member (+) : ^T * ^U -> ^T), value2 : ^U) =
    value1 + value2

// 声明多个约束时使用`and`
type Class<'T,'U when 'T : equality and 'U : equality> =
    class end
```

### F-Bound

此处仅演示其基本应用，相关概念性内容请参考[C#泛型编程](./csharp.md)中的相关内容。

```fsharp
// F#不允许在定义点声明`'T :> Shape<'T>`
[<AbstractClass>]
type Shape<'T>() =
    member this.SetColor(color: string): 'T =
        printfn "Setting color to %s" color
        // 强制类型转换(T)this，先上转为`obj`再下转`'T`
        this :> obj :?> 'T
    abstract member GetArea: unit -> double

type Circle(radius: double) =
    inherit Shape<Circle>()
    member val Radius = radius with get, set
    override this.GetArea() =
        Math.PI * this.Radius * this.Radius
    // 用于支持链式调用
    member this.SetRadius(newRadius: double) =
        this.Radius <- newRadius
        this

// 限制类型的调用点声明约束
let op1<'T when 'T :> Shape<'T>> (s: 'T): double =
    s.SetColor("blue").GetArea()

// 限制成员的调用点声明约束(SRTP场景)
let inline op2<'T when 'T : (member SetColor: string -> 'T) and 'T : (member GetArea: unit -> double)> (s: 'T) : double =
    s.SetColor("blue").GetArea()
```

## 可变性

F#语法中没有原生的类似`in`/`out`来声明协变和逆变的语法，默认都是不变，而协变和逆变效果可以模拟实现。

> 语言功能讨论: [Covariance/contravariance language support](https://github.com/fsharp/fslang-suggestions/issues/162)

### 协变

> + [Flexible Types](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/flexible-types)

使用*灵活类型*来实现协变效果。\
*灵活类型注释*表示该参数、变量或者值是与指定类型兼容。其语法为`#type`，功能上实际等效于泛型约束`'T when 'T :> type`。

```fsharp
type Animal(name: string) =
    member _.Name = name

type Dog(name: string) =
    inherit Animal(name)
    member _.Bark() = printfn "%s: Woof!" name

type Cat(name: string) =
    inherit Animal(name)
    member _.Meow() = printfn "%s: Meow!" name

// 函数声明，以灵活类型的方式声明约束
let print (s: seq<#Animal>) =
    s |> Seq.iter (fun x -> x.Name |> printfn "name: %s")

// 实际等效这种写法
let print<'T when 'T :> Animal> (s: seq<'T>) =
    s |> Seq.iter (fun x -> x.Name |> printfn "name: %s")

let dogs = [ Dog("Buddy"); Dog("Max") ]
print dogs

let cats = [ Cat("Buddy"); Cat("Max") ]
print cats
```

### 逆变

实际应用很受限，此处代码演示其能力范围。

```fsharp
open System.Collections.Generic

// 定义一个通用的 Animal 比较器（按名字长度排序）
let animalComparer = 
    { new IComparer<Animal> with
        member _.Compare(x, y) = compare x.Name.Length y.Name.Length }

let dog1 = Dog("Rex")
let dog2 = Dog("Charlie")

// 直接将`IComparer<Animal>`当作`IComparer<Dog>`传给泛型函数会报错，显式进行逆变转换
let dogComparer: IComparer<Dog> = animalComparer :?> IComparer<Dog>

let compare (comp: IComparer<'T>) (x: 'T) (y: 'T) =
    comp.Compare(x, y)

dogComparer.Compare(dog1, dog2) |> printfn "%d"     // 类型完全匹配
animalComparer.Compare(dog1, dog2) |> printfn "%d"  // 参数类型兼容 编译器无告警

compare dogComparer dog1 dog2 |> printfn "%d"       // 类型完全匹配
compare animalComparer dog1 dog2 |> printfn "%d"    // dog1/dog2隐式转换为兼容类型Animal 编译器警告
(dog1, dog2) ||> compare dogComparer |> printfn "%d"    // 类型完全匹配
(dog1, dog2) ||> compare animalComparer |> printfn "%d" // 类型不匹配，编译器报错
```
