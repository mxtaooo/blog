---
title: F-Bounded Polymorphism
tags: ["泛型", "F-Bounded", "C#", "F#", "Java", "Scala", "Python"]
date: 2026-12-09
modified: 2026-12-31 13:45:00
---

# F-Bounded Polymorphism

> [!TIP] 🤣*知识债清偿计划* -- 2026-12

> 相关资料：
> + 原始论文: [F-Bounded Polymorphism for Object-Oriented Programming](https://www.cs.utexas.edu/~wcook/papers/FBound89/CookFBound89.pdf)
> + 维基百科: [Bounded quantification - F-bounded quantification](https://en.wikipedia.org/wiki/Bounded_quantification#F-bounded_quantification)
> + 博客文章:
>   + [写了几年 Go 泛型，你真正用过“泛型自引用”吗？](https://tech1024.com/original/5182)
>   + [F-Bounded Polymorphism](https://iota.huohuo.moe/FBoundedPoly.html)
>   + [F-bounded Polymorphism](https://web.archive.org/web/20220810044654/https://blog.lishunyang.com/2020/09/f-bounded-polymorphism.html)
> + 其他资料:
>   + [奇异重现模板模式](https://zh.wikipedia.org/wiki/%E5%A5%87%E5%BC%82%E9%87%8D%E7%8E%B0%E6%A8%A1%E6%9D%BF%E6%A8%A1%E5%BC%8F)
>   + [Curiously recurring template pattern](https://en.wikipedia.org/wiki/Curiously_recurring_template_pattern)

该能力的*官方/正式*中文译名可以是*F-有界多态*、*F-界限多态*或*F-边界多态*。\
可以看作泛型编程技巧，通常用于面向对象编程中，帮助在继承层次结构中实现*类型参数的自引用*。这个技巧在做流式接口设计、构建DSL或者处理复杂类型时非常有用。\
通常用于实现以下模式：基类定义了一个泛型方法，该方法返回值类型是自身或子类。而子类继承基类时，能够实现这个方法并返回自己的类型。

> [!WARNING] 核心缺陷
> F-Bounded存在子类型约束漏洞，无法阻止继承时传入错误类型。以下代码简要演示该问题，实现时应特别注意。

```csharp
// 定义抽象基类
// 1. 类型参数约束处体现F-Bounded
// 2. `SetColor`方法返回`T`，实际应当为子类自身
public abstract class Shape<T> where T : Shape<T>
{
    public T SetColor(string color)
    {
        Console.WriteLine($"Setting color to {color}");
        return (T)this;
    }

    // ...
}

// 正确实现
public class Circle : Shape<Circle>
{
    public void PrintCircle() => Console.WriteLine("PrintCircle");

    // ...
}

// 错误实现
public class Rectangle : Shape<Circle>
{
    public void PrintRectangle() => Console.WriteLine("PrintRectangle");

    // ...
}

public class Program
{
    public static void Main()
    {
        var rect = new Rectangle(); // 正常编译、正常运行
        rect.SetColor("blue")       // 正常编译、运行出错: System.InvalidCastException: Unable to cast object of type 'Rectangle' to type 'Circle'.
            .PrintCircle();
    }
}

```

下文简要介绍各语言中的常规实现方式，不涉及其他泛型相关内容。

## C#

```csharp
using System;

// 定义抽象基类
// 1. 类型参数约束处体现F-Bounded
// 2. `SetColor`方法返回`'T`，实际应当为子类自身
// 3. 声明抽象成员
public abstract class Shape<T> where T : Shape<T>
{
    public string Color { get; set; }
    public T SetColor(string color)
    {
        Console.WriteLine($"setting color: {color}");
        this.Color = color;
        return (T)this;
    }
    public abstract double GetArea();
}

// 继承抽象基类实现具体类
// 1. 实现抽象成员
// 2. 新增属性和方法成员，且支持链式调用
public class Circle : Shape<Circle>
{
    public double Radius { get; set; }
    public Circle(double radius)
    {
        Radius = radius;
    }
    public override double GetArea()
    {
        return Math.PI * Radius * Radius;
    }
    // 可以链式调用 SetColor 方法
    public Circle SetRadius(double radius)
    {
        Radius = radius;
        return this;
    }
}

public class Rectangle : Shape<Rectangle>
{
    public double Width { get; set; }
    public double Height { get; set; }
    public Rectangle(double width, double height)
    {
        Width = width;
        Height = height;
    }
    public override double GetArea()
    {
        return Width * Height;
    }
    public Rectangle SetDimensions(double width, double height)
    {
        Width = width;
        Height = height;
        return this;
    }
}

// 测试 F-Bound
class Program
{
    // 定义处理函数，此处也要给出明确约束
    static void PrintShape<T>(T shape) where T: Shape<T>
    {
        Console.WriteLine($"Color: {shape.Color}; Area: {shape.GetArea()}");
    }
    
    static void Main(string[] args)
    {
        Circle circle = new Circle(5);
        circle.SetColor("Red").SetRadius(10);
        PrintShape(circle);

        Rectangle rectangle = new Rectangle(4, 5);
        rectangle.SetColor("Blue").SetDimensions(6, 7);
        PrintShape(rectangle);
    }
}
```

## F#

> [!TIP]
> F#是函数式优先的编程语言，功能上支持面向对象编程，也能实现F-Bounded，但实际开发中更推荐*可区分联合*及*模式匹配*等其他更“函数式”风格的等效实现。\
> [F#泛型编程](./fsharp.md)中探讨了F#泛型相关的其他内容。

```fsharp
open System

// 定义抽象基类
// 1. 类型参数约束处体现F-Bounded
// 2. `SetColor`方法返回`'T`，实际应当为子类自身
// 3. 声明抽象成员
[<AbstractClass>]
type Shape<'T when 'T :> Shape<'T>>() =
    member val Color: string = String.Empty with get, set
    member this.SetColor(color: string): 'T =
        printfn "setting color: %s" color
        this.Color <- color
        this :?> 'T
    abstract member GetArea: unit -> double

// 继承抽象基类实现具体类
// 1. 实现抽象成员
// 2. 新增属性和方法成员，且支持链式调用
type Circle(radius: double) =
    inherit Shape<Circle>()
    override this.GetArea() = Math.PI * this.Radius * this.Radius
    member val Radius = radius with get, set
    member this.SetRadius(newRadius: double) =
        printfn "setting radius: %f" radius
        this.Radius <- newRadius
        this

type Rectanlge(width: double, height: double) =
    inherit Shape<Rectanlge>()
    override this.GetArea() = this.Width * this.Height
    member val Width = width with get, set
    member val Height = height with get, set
    member this.SetValue(width: double, height: double): Rectanlge =
        this.Width <- width
        this.Height <- height
        this

// 定义处理函数，此处也要给出明确约束
let printShape<'T when 'T :> Shape<'T>> (s: 'T) = 
    printfn "Color: %s; Area: %f" s.Color (s.GetArea())

// 构造实例、操作实例
let c = Circle(1.0)
c.SetColor("blue").SetRadius(1.5) |> printShape

let r = Rectanlge(1.0, 2.0)
r.SetColor("red").SetValue(1.5, 2.5) |> printShape

// 扩展: 处理函数可以有另外的写法，以静态解析类型参数方式给出成员约束，详细信息可参考F#泛型编程中的相关内容
let inline printShapeSRTP<'T when 'T: (member Color: string) and 'T: (member SetColor: string -> 'T) and 'T: (member GetArea: unit -> float)> (s: 'T) =
    printfn "current color: %s" s.Color
    s.SetColor("green").Color |> printfn "now, current color: %s"
    printfn "Color: %s; Area: %f" s.Color (s.GetArea())

printShapeSRTP c
```

## Java

```java
// 1. 定义抽象基类，使用递归泛型 <T extends Shape<T>> 实现 F-Bounded 约束
abstract class Shape<T extends Shape<T>> {
    private String color;

    public String getColor() {
        return color;
    }

    // 消除编译器警告
    @SuppressWarnings("unchecked")
    public T setColor(String color) {
        System.out.println("setting color: " + color);
        this.color = color;
        // 由于类型擦除的存在，此处会触发编译器警告：未经检查的强制转换
        return (T) this;
    }

    public abstract double getArea();
}

// 2. 继承抽象基类实现具体类 Circle
class Circle extends Shape<Circle> {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    public double getRadius() {
        return radius;
    }

    @Override
    public double getArea() {
        return Math.PI * radius * radius;
    }

    // 支持链式调用
    public Circle setRadius(double radius) {
        this.radius = radius;
        return this;
    }
}

// 3. 继承抽象基类实现具体类 Rectangle
class Rectangle extends Shape<Rectangle> {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double getWidth() {
        return width;
    }

    public double getHeight() {
        return height;
    }

    @Override
    public double getArea() {
        return width * height;
    }

    public Rectangle setDimensions(double width, double height) {
        this.width = width;
        this.height = height;
        return this;
    }
}

// 4. 测试 F-Bounded 约束
public class Main {
    // 泛型方法同样使用 <T extends Shape<T>> 约束
    public static <T extends Shape<T>> void printShape(T shape) {
        System.out.printf("Color: %s; Area: %f%n", shape.getColor(), shape.getArea());
    }

    public static void main(String[] args) {
        Circle circle = new Circle(5);
        circle.setColor("Red").setRadius(10);
        printShape(circle);

        Rectangle rectangle = new Rectangle(4, 5);
        rectangle.setColor("Blue").setDimensions(6, 7);
        printShape(rectangle);
    }
}
```

## Scala

```scala
// 1. 定义抽象基类，使用递归泛型实现 F-Bounded 约束
abstract class Shape[T <: Shape[T]] {
  private var color: String = _

  def getColor: String = color

  def setColor(color: String): T = {
    println(s"setting color: $color")
    this.color = color
    this.asInstanceOf[T]
  }

  def getArea: Double
}

// 2. 继承抽象基类实现具体类 Circle
final class Circle(private var radius: Double)
    extends Shape[Circle] {

  def getRadius: Double = radius

  override def getArea: Double =
    math.Pi * radius * radius

  def setRadius(radius: Double): Circle = {
    this.radius = radius
    this
  }
}

// 3. 继承抽象基类实现具体类 Rectangle
final class Rectangle(
    private var width: Double,
    private var height: Double
) extends Shape[Rectangle] {

  def getWidth: Double = width
  def getHeight: Double = height

  override def getArea: Double =
    width * height

  def setDimensions(width: Double, height: Double): Rectangle = {
    this.width = width
    this.height = height
    this
  }
}

// 4. 测试 F-Bounded 约束
object Main {
  // 泛型方法同样使用约束
  def printShape[T <: Shape[T]](shape: T): Unit =
    println(f"Color: ${shape.getColor}; Area: ${shape.getArea}%f")

  def main(args: Array[String]): Unit = {
    val circle = new Circle(5)
    circle.setColor("Red").setRadius(10)
    printShape(circle)

    val rectangle = new Rectangle(4, 5)
    rectangle.setColor("Blue").setDimensions(6, 7)
    printShape(rectangle)
  }
}
```

## Python

> 标准F-Bounded实现

```python
from abc import ABC, abstractmethod
import math
from typing import cast

# 1. 定义抽象基类，使用 F-Bounded 约束 [T: Shape[T]]
class Shape[T: Shape[T]](ABC):
    def __init__(self) -> None:
        self.color: str = ""

    def set_color(self, color: str) -> T:
        print(f"setting color: {color}")
        self.color = color
        # 静态检查器无法在基类内部确信 self 一定是子类 T，因此需要 cast(T, self)
        return cast(T, self)

    @abstractmethod
    def get_area(self) -> float: ...

# 2. 继承抽象基类，将自身作为泛型参数传入
class Circle(Shape["Circle"]):
    def __init__(self, radius: float) -> None:
        super().__init__()
        self.radius = radius

    def get_area(self) -> float:
        return math.pi * self.radius * self.radius

    def set_radius(self, radius: float) -> "Circle":
        self.radius = radius
        return self

class Rectangle(Shape["Rectangle"]):
    def __init__(self, width: float, height: float) -> None:
        super().__init__()
        self.width = width
        self.height = height

    def get_area(self) -> float:
        return self.width * self.height

    def set_dimensions(self, width: float, height: float) -> "Rectangle":
        self.width = width
        self.height = height
        return self

# 3. 泛型处理函数，同样加上 F-Bounded 约束
def print_shape[T: Shape[T]](shape: T) -> None:
    print(f"Color: {shape.color}; Area: {shape.get_area():.2f}")

# 测试运行
circle = Circle(5)
circle.set_color("Red").set_radius(10)  # 链式调用完全类型安全
print_shape(circle)

rectangle = Rectangle(4, 5)
rectangle.set_color("Blue").set_dimensions(6, 7)
print_shape(rectangle)
```

> 基于自引用的简化实现 \
> 在C#和Java中，F-Bounded很大一部分用途是为了解决*父类方法返回子类自身类型(链式调用)*，因为这些语言早期没有原生`Self`类型。

```python
from abc import ABC, abstractmethod
import math
from typing import Self

# 基类无需泛型参数，直接返回 Self
class Shape(ABC):
    def __init__(self) -> None:
        self.color: str = ""

    def set_color(self, color: str) -> Self:
        print(f"setting color: {color}")
        self.color = color
        return self  # 无需 cast，类型检查器原生理解 Self 就是当前调用者子类

    @abstractmethod
    def get_area(self) -> float: ...

class Circle(Shape):
    def __init__(self, radius: float) -> None:
        super().__init__()
        self.radius = radius

    def get_area(self) -> float:
        return math.pi * self.radius * self.radius

    def set_radius(self, radius: float) -> Self:
        self.radius = radius
        return self

# 普通函数直接接收基类 Shape 即可
def print_shape(shape: Shape) -> None:
    print(f"Color: {shape.color}; Area: {shape.get_area():.2f}")

circle = Circle(5)
circle.set_color("Red").set_radius(10)  # 推断为Circle
print_shape(circle)
```
