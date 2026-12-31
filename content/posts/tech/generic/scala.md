---
title: Scala泛型编程
description: Scala泛型编程，涉及基本语法、泛型可变性(协变逆变和不变)、泛型约束(上界和下界)、其他高级内容
tags: ["泛型", "Scala"]
date: 2026-12-31
---

# Scala泛型编程

> [!TIP] 🤣*知识债清偿计划* -- 2026-12

> 2026, last dance🤣

Scala是混合范式编程语言，支持面向对象与函数式编程，语言能力相当完备且强大。截至文章整理时(2026-12-31)，最新版本是3.10.1，最新LTS是3.9.0。\
考虑2.x与3.x变更较大，且很多项目实际还在用2.x分支(甚至Spark 4.x刚刚弃用2.12，切换至2.13)，因此本文将关注以下几个主要版本：3.9.x(最新LTS)、3.3.x(LTS)、2.13.x(广泛应用中)、2.12.x(简要覆盖)。

关于新版本的兼容策略([*Binary Compatibility*](https://docs.scala-lang.org/scala3/reference/language-versions/binary-compatibility.html) & [*Source Compatibility*](https://docs.scala-lang.org/scala3/reference/language-versions/source-compatibility.html))，保证二进制/字节码兼容，但不保证源代码兼容，小版本升级也可能会新增/弃用部分语法且不兼容，因此只关注长期支持版本。

> 部分文档
> + [Scala 3 Reference](https://docs.scala-lang.org/scala3/reference/)
> + [Scala Language Specification Version 3.4](https://scala-lang.org/files/archive/spec/3.4/)
> + [Scala Language Specification Version 2.13](https://scala-lang.org/files/archive/spec/2.13/)
> + [Scala Language Specification Version 2.12](https://scala-lang.org/files/archive/spec/2.12/)

> Playground: [Scastie](https://scastie.scala-lang.org/) (官方提供，可以指定语言版本)

## 基本语法

本节简要介绍泛型的基本使用。

> 泛型基本使用的语法在这些语言版本中是兼容的。

### 泛型特质、泛型类与泛型方法

```scala
// 泛型特质
trait Container[T] {
  def value: T
}

// 泛型类
class Box[T](val value: T) extends Container[T]

// 泛型方法
def swap[A, B](tuple: (A, B)): (B, A) = (tuple._2, tuple._1)
```

### 类型成员

> 可以在特质中指定类型成员，在实现时指定其类型，实际上也会有类似*泛型*的效果。

```scala
// 包含类型成员的特质
trait Container {
  type T
  def value: T
}

// 指定成员类型
class IntBox(val value: Int) extends Container {
    type T = Int
}
```

> [!NOTE]
> 应当注意其使用场景不同，`Box[T] extends Container[T]`依然可以由最终调用方指定具体类型，适用于集合、容器等通用抽象场景；若类型更侧重于某个具体实现所关联的*内部类型*，调用方只是使用，无需或不应关注内部细节，此时适用类型成员。

## 泛型约束

类型约束主要包含上界、下界、上下文界定，基本写法如下表。

| 类型 | 语法 | 说明 |
| - | - | - |
| 上界 | `T <: U` | `T`是`U`自身或子类型 |
| 下界 | `T >: U` | `T`是`U`自身或父类型 |
| 上下文界定 | `T : Op` | 当前作用域必须存在类型为`Op[T]`的隐式值 |

当多种约束复合出现时，参考下表。

| - | 2.12/2.13 | 3.3(LTS) | 3.9(LTS) |
| - | - | - | - |
| 上下界并存 | `T >: Low <: High` | `T >: Low <: High` | `T >: Low <: High` |
| 多重上界(且) | `T <: A with B` | `T <: A & B` | `T <: A & B` |
| 多重上界(或) | 原生不支持 | `T <: A \| B` | `T <: A \| B` |
| 多上下文界定 | `T: TC1 : TC2` + `implicitly` | `T: TC1 : TC2` + `summon` | `T: {TC1 as a, TC2 as b}`|
| 上界+上下文界定 | `T <: High : TC1 : TC2` | `T <: High : TC1 : TC2` | `T: High : {TC1 as a, TC2 as b}` |
| 多参数约束证明 | `(implicit ev: A <:< B)` | `(using ev: A <:< B)` | `(using ev: A <:< B)` |

> 3.x中多重约束`A & B`等价于`B & A`，是真正可交换的交集类型，比2.x中的`with`在类型推导上更严谨。

> 2.12/2.13原生不支持联合类型，当限制`T`只能`A`或`B`，可以参考如下方式实现。

```scala
// 2.12 / 2.13
sealed trait IntOrString[T]
object IntOrString {
  implicit val intEv: IntOrString[Int] = new IntOrString[Int] {}
  implicit val strEv: IntOrString[String] = new IntOrString[String] {}
}
def handle[T: IntOrString](x: T): Unit = println(x)
```

> [!NOTE] F-Bounded
> Scala具备*F-有界约束*实现能力，相关概念及实现请参考文章[F-Bounded Polymorphism](./f-bounded.md)中的相关内容

### 上界(Upper Bounds)

`T <: A`要求`T`必须是`A`自身或子类型。

> 适用于2.12 2.13 3.x

```scala
class Animal
class Dog extends Animal

// 方法接受Animal及其子类
def makeSound[T <: Animal](animal: T): Unit = println(animal)
```

#### 命名元组(Named Tuples)

该能力是在3.5支持、3.7改进、3.9成熟，极大简化泛型元编程与结构体类型推导。代码演示。

```scala
// 泛型处理任意具有特定字段结构的命名元组
type Person = (name: String, age: Int)

def greet[T <: (name: String, age: Int)](p: T): String =
  s"Hello, ${p.name}!"

val p: Person = (name = "Alice", age = 30)
greet(p)
```

> 注意命名元组的元素数量、名称和顺序都参与类型匹配，扩充字段的元组不再符合约束。

### 下界(Lower Bounds)

`T >: A`要求`T`必须是`A`自身或超类型。常用于逆变或集合追加元素场景。

```scala
sealed trait Animal
case class Cat(name: String) extends Animal
case class Dog(name: String) extends Animal

trait Shelter[+A] {
  def animal: A

  // 类型参数A声明协变，直接放在参数位置与协变规则冲突。
  // 新的类型参数`B >: A`允许方法接收与原类型兼容的值，并且返回能容纳新值的容器
  def add[B >: A](newAnimal: B): Shelter[B] =
    new SimpleShelter(newAnimal)
}

class SimpleShelter[+A](val animal: A) extends Shelter[A]

val cats: Shelter[Cat] = new SimpleShelter(Cat("Mimi"))
val animals: Shelter[Animal] = cats.add(Dog("Rex"))
```

> 下界约束尤其适用于*输入可能是更宽泛的类型，而结果类型需要相应扩大*的API，例如协变的不可变容器。

### 上下文界定(Context Bounds)

`T : Op`要求当前作用域内必须存在一个类型为`Op[T]`的隐式值，常见场景是`T : Ordering`。\
这是Type Class模式的核心语法糖，主要是用于声明*需要某个类型类能力*的简洁写法。

> 2.12/2.13中常用`implicit`/`implicitly`来声明/捕获隐式值。3.x兼容该语法。

```scala
// 类型参数声明约束，方法中捕获该值使用
def max[T: Ordering](x: T, y: T): T = {
  val ord = implicitly[Ordering[T]]
  ord.max(x, y)
}

// 直接声明并使用隐式值
def max[T](x: T, y: T)(implicit ord: Ordering[T]): T =
  ord.max(x, y)
```

> 可以声明多种约束，使用时主要考虑当前方法是需要显式使用该值还是只需确保存在即可。

```scala
def op[T: Op1 : Op2](t: T): Unit = {
    val op1 = implicitly[Op1[T]]
    val op2 = implicitly[Op2[T]]
    op1(t)
    op2(t)
}

def op[T](t: T)(implicit op1: Op1[T], op2: Op2[T]): Unit = {
    op1(t)
    op2(t)
}
```

> 3.x中常用`using`/`summon`来声明/捕获隐式值。只是关键字更新。

```scala
// 类型参数声明约束，方法中捕获该值使用
def max[T: Ordering](x: T, y: T): T = {
  val ord = summon[Ordering[T]]
  ord.max(x, y)
}

// 直接声明并使用隐式值
def max[T](x: T, y: T)(using ord: Ordering[T]): T =
  ord.max(x, y)
```

> 同样支持的多约束。

```scala
def op[T: Op1 : Op2](t: T): Unit = {
    val op1 = summon[Op1[T]]
    val op2 = summon[Op2[T]]
    op1(t)
    op2(t)
}

def op[T](t: T)(using op1: Op1[T], op2: Op2[T]): Unit = {
    op1(t)
    op2(t)
}
```

> 3.9中改进上下文界定语法，指定约束时可以同时使用`as`命名。同时支持抽象类型成员上的上下文界定。

```scala
// 3.9.x

// 单个约束
def max[T: Ordering as ord](x: T, y: T): T = {
  ord.max(x, y)
}
// 多个约束
def op[T: {Op1 as op1, Op2 as op2}](t: T): Unit = {
    op1(t)
    op2(t)
}

// 抽象类型成员也支持上下文界定(自动展开为deferred given)
trait SortableCollection:
  type Element: Ordering
  def elements: List[Element]

// 多态函数支持上下文界定

// 定义一个自带 Ordering 约束的多态函数值
val genericMax: [T: Ordering] => (T, T) => T =
  [T: Ordering as ord] => (x: T, y: T) => if ord.gt(x, y) then x else y

val res = genericMax(10, 20) // 20
```

### ~~视图界定(View Bounds)~~/显式转换

> 这是早期语法，后期实际已废弃，2.12标记为`@deprecated`，2.13官方建议使用上下文界定`T: ({type λ[#] = X => U})#λ`或直接传参`implicit ev: T => U`，3.x中彻底废弃，需显式使用`using Conversion[T, U]`。

`T <% U`要求类型`T`能隐式转换成类型`U`，由于隐式转换藏在类型约束里，转换发生位置、转换函数并不直观，尤其是多个候选转换并存时，查找和错误难以处理。

> 2.12还可以使用`T <% U`，但编译器会给出警告

```scala
// <= 2.12 
// 要求编译器找到由T到String的隐式转换
def asString[T <% String](value: T): String =
  value

case class UserId(value: String)
// 声明隐式转换
implicit def userIdToString(id: UserId): String = id.value
// 编译器自动调用这个隐式转换
val s = asString(UserId("u-123"))
```

> 2.13中`T <% U`不可用，可以显式声明需要函数

```scala
// 2.13
// 显式要求需要隐式转换函数
def asString[T](value: T)(implicit convert: T => String): String =
  convert(value)

val s = asString(UserId("u-123"))
```

> 3.x中建议使用`Conversion[T, U]`

```scala
import scala.language.implicitConversions

case class UserId(value: String)

// 声明并定义转换
given Conversion[UserId, String] with
  def apply(id: UserId): String = id.value

// 声明需要转换
def asString[T](value: T)(using convert: Conversion[T, String]): String =
  convert(value)

val result = asString(UserId("u-123"))
```

> 3.9正式稳定了`into`关键字。当泛型方法参数标记为`into[T]`时，调用方无需导入`scala.language.implicitConversions`即可触发目标类型的隐式转换(`Conversion[A, T]`)。

```scala
case class UserId(value: Long)
given Conversion[Long, UserId] = UserId(_)

// 明确允许调用者传入 Long 自动转换为 UserId
def findUser(id: into[UserId]): Unit = println(id)

findUser(1001L) // 无需 import scala.language.implicitConversions
```

> `given`是3.x引入的语法，用于定义可以由编译器自动查找使用的上下文值，类似`implicit val`/`implicit object`，搭配`using`使用。大致可记为`given`提供上下文实例，`using`声明需要上下文实例，`summon`在当前上下文中取出实例。

## 泛型可变性

泛型可变性决定当存在继承关系`Sub <: Base`时，泛型*容器*`C[Sub]`与`C[Base]`之间的子类型关系。\
语言提供专门的语法，支持在声明时明确可变性。

| - | 类型 | 关系 | 场景 |
| - | - | - | - |
| `T` | 不变 | 无子类型关系 | 可变集合(`Array[T]`/`ArrayBuffer[T]`等) |
| `+T` | 协变 | `C[Sub] <: C[Base]` | 生产者/只读容器(`List[+T]`/`Option[+T]`等) |
| `-T` | 逆变 | `C[Base] <: C[Sub]` | 消费者/处理器(`Function[+T, -R]`/`Ordering[-T]`等) |

> 2.12/2.13/3.x通用

```scala
class Animal
class Cat extends Animal

// 协变：适合输出（返回值位置）
class ReadOnlyBox[+T](val value: T)
val catBox: ReadOnlyBox[Cat] = new ReadOnlyBox(new Cat)
val animalBox: ReadOnlyBox[Animal] = catBox // 合法：能取出猫的容器可以当作取出动物的容器使用

// 逆变：适合输入（参数位置）
trait Printer[-T] {
  def print(item: T): Unit
}
val animalPrinter: Printer[Animal] = (a: Animal) => println("Animal")
val catPrinter: Printer[Cat] = animalPrinter // 合法：能打印所有动物的打印机也能打印猫
```

## 其他重要能力

语言具备强大且相对完善的函数式编程能力，类型系统非常有深度，此处简要记录部分，未能全面且深入的覆盖。

### 广义类型约束

用于在方法级别验证或证明两个类之间的关系，常见于标准库`Predef`中。广义类型约束不是运行时检查；它们主要在编译期帮助编译器验证类型关系\
`A =:= B`用于证明`A`和`B`是完全相同的类型。\
`A <:< B`用于证明`A`是`B`的子类型。\
`A <%< B`视图证明，保证要么`A`是`B`的子类型，要么存在由`A`到`B`的隐式转换路径。2.13起已经废弃并移除。

> 相同性证明

```scala
// 3.x
def identityAs[A, B](value: A)(using ev: A =:= B): B = ev(value)

val n: Int = identityAs[Int, Int](42)

// identityAs[Int, String](42) // 编译失败：Int 与 String 不相同
```

> 子类型证明

```scala
// 3.x

trait Animal
case class Cat(name: String) extends Animal

def asAnimal[A, B](value: A)(using ev: A <:< B): B = ev(value)

val animal: Animal = asAnimal[Cat, Animal](Cat("Mimi"))

// asAnimal[Animal, Cat](new Animal {}) // 编译失败：Animal 不是 Cat 的子类型
```

> 视图证明

```scala
// 仅用于说明旧语法；现代 Scala 中已不可用
def asTarget[A, B](value: A)(implicit ev: A <%< B): B = ev(value)
```
```scala
// 3.x
// 确实需要转换的场景可以显式要求 Conversion[A, B]

case class UserId(value: String)

given Conversion[UserId, String] with
  def apply(id: UserId): String = id.value

def asTarget[A, B](value: A)(using ev: Conversion[A, B]): B =
  ev(value)

val text: String = asTarget[UserId, String](UserId("u-123"))
```

### 高阶类型

> 相关内容在[*Higher Kinded Type - 高阶类类型*](./higher-kinded-type.md)中已有探讨，此处作简要记录。

允许将*类型构造器*作为泛型参数传递，是函数式编程库的基石。\
2.12中需要开启`import scala.language.higherKinds`或编译参数`-language:higherKinds`才能消除警告；后续版本中高阶类型成为一等公民，可以直接使用。

```scala
// 2.x
trait Functor[F[_]] {
  def map[A, B](fa: F[A])(f: A => B): F[B]
}

implicit val listFunctor: Functor[List] =
  new Functor[List] {
    def map[A, B](fa: List[A])(f: A => B): List[B] =
      fa.map(f)
  }

def increment[F[_]](fa: F[Int])
    (implicit F: Functor[F]): F[Int] =
  F.map(fa)(_ + 1)

val result: List[Int] = increment(List(1, 2, 3))
```

```scala
// 3.x

trait Functor[F[_]] {
  def map[A, B](fa: F[A])(f: A => B): F[B]
}

given Functor[List] with
  def map[A, B](fa: List[A])(f: A => B): List[B] =
    fa.map(f)

def increment[F[_]](fa: F[Int])(using F: Functor[F]): F[Int] =
  F.map(fa)(_ + 1)

val result: List[Int] = increment(List(1, 2, 3))
// List(2, 3, 4)
```

### 存在类型

存在类型表示*存在某个类型，但这个类型具体是什么被隐藏*。常用逻辑符号写作`$∃T.F[T]$`：存在一个类型`T`，使得`F[T]`成立，但使用者不一定知道`T`是什么。

> 2.x中存在专用的`forSome`语法，3.x已移除。

```scala
// 2.x

def describe(xs: List[T] forSome { type T }): String =
  s"列表长度：${xs.length}"

// 类型成员也可以表达隐藏具体类型的情况
trait Box {
  type A
  def value: A
}
def inspect(box: Box): String =
  box.value.toString
```

```scala
// 3.x
def describe(xs: List[?]): String =
  s"列表长度：${xs.length}"
```

也可以带上类型约束

```scala
// 以下代码只演示语法，实际语义可能不适用

// 2.x
def sum(xs: List[T] forSome { type T <: java.lang.Number }): Double =
  xs.foldLeft(0.0)((acc, x) => acc + x.doubleValue())

// 3.x
def sum(xs: List[? <: java.lang.Number]): Double =
  xs.foldLeft(0.0)((acc, x) => acc + x.doubleValue())
```

### 类型Lambda

实质是类型计算能力，类型偏构造场景中常见，*固定一部分参数，保留其余参数*。\
2.x需要借助复杂的类型结构投影`({type λ[X] = Map[String, X]})#λ`或编译器插件；3.x原生支持`[X] =>> Map[String, X]`。

```scala
// 2.x
type StringMap = ({type X[V] = Map[String, V]})#X
val m: StringMap[Int] = Map("a" -> 1)

// 3.x
type StringMap = V =>> Map[String, V]
val m: StringMap[Int] = Map("a" -> 1)
```

> 甚至可以是更复杂的高阶类型、函数类型等。

### 多态函数类型

> 3.x新增能力

多态函数类型表示*函数本身对于任意类型参数都适用*。

```scala
val identity: [A] => A => A =
  [A] => (value: A) => value

val n: Int = identity[Int](42)
val s: String = identity[String]("hello")
```

参考以上代码，其中`[A] => A => A`表示：对任意类型`A`，这是个接收`A`返回`A`的函数。甚至可以把多态函数作为参数传递。

```scala
def useIdentity(f: [A] => A => A): (Int, String) =
  (f[Int](1), f[String]("hi"))

val result = useIdentity(identity)
// (1, "hi")
```

泛型方法是*方法可以对多种类型调用*；​多态函数类型则让*这种对多种类型都适用的函数*可以作为值传递。

> 3.9新增支持参数的上下文界定

```scala
// 3.9+

val max: [T: Ordering] => (T, T) => T =
  [T: Ordering as ord] => (x: T, y: T) => if ord.gt(x, y) then x else y

val res = genericMax(10, 20) // 20
```
