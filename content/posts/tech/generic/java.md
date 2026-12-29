---
title: Java泛型编程
description: Java泛型编程，涉及基本语法、泛型可变性(协变逆变和不变)、泛型约束(上界和下界)
tags: ["泛型", "Java"]
date: 2026-12-29
---

# Java泛型编程

> [!TIP] 🤣*知识债清偿计划* -- 2026-12

> [!NOTE]
> 截至目前(2026-12) \
> 语言和虚拟机的最新版本是27，该版本于2026-09发布 \
> 最新的LTS版本是25，该版本于2025-09发布 \
> 后续的LTS版本是29，预计将于2027-09发布 \
> 版本支持计划：[Oracle Java SE Support Roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) \
> Java SE官方文档：[Java Platform, Standard Edition Documentation](https://docs.oracle.com/en/java/javase/index.html) \
> 语言和虚拟机规范：[Java Language and Virtual Machine Specifications](https://docs.oracle.com/javase/specs/) \
> 本文内容以最新LTS版本(25)为基准，简要来看语言方面25->27仅升级模式匹配相关能力，泛型相关内容没有变动。

> [!NOTE] 语言规范中涉及泛型的内容
> + [4.4. Type Variables](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.4)
> + [4.5. Parameterized Types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.5)
> + [8.1.2. Generic Classes and Type Parameters](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.1.2)
> + [8.4.4. Generic Methods](https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4.4)
> + [9.1.2. Generic Interfaces and Type Parameters](https://docs.oracle.com/javase/specs/jls/se25/html/jls-9.html#jls-9.1.2)

> [!NOTE] [dev.java](https://dev.java)语言教程中涉及泛型的内容
> + [Generics](https://dev.java/learn/language/fp/generics/)
> + + [Introducing Generics](https://dev.java/learn/language/fp/generics/intro/)
> + + [Type Inference](https://dev.java/learn/language/fp/generics/type-inference/)
> + + [Wildcards](https://dev.java/learn/language/fp/generics/wildcards/)
> + + [Type Erasure](https://dev.java/learn/language/fp/generics/type-erasure/)
> + + [Restriction on Generics](https://dev.java/learn/language/fp/generics/restrictions/)

> [!NOTE] 在线代码
> [The Java Playground](https://dev.java/playground/)

## 基本语法

本节简要介绍泛型在Java中的基本使用。

### 泛型接口、泛型类和泛型方法

```java
// 泛型接口
interface Repository<T> {
    void save(T item);
}

// 泛型类
class Box<T> implements Repository<T> {
    private T content;

    @Override
    public void save(T item) {
        this.content = item;
    }

    public T get() {
        return content;
    }
}

class Util {
    // 泛型方法
    public static <E> void printArray(E[] elements) {
        for (E element : elements) {
            System.out.println(element);
        }
    }
}
```

> 泛型函数式接口 \
> 接口中**有且仅有一个抽象方法**，可以包含多个默认方法(`default`)、静态方法(`static`)、显式声明覆盖`java.lang.Object`中的`public`方法。\
> 可以加上`@FunctionalInterface`注解，编译器会校验*单一抽象方法*的约束。注解本身非强制，满足约束即可作为函数式接口使用，也保持历史接口兼容性(例如`Runnable`/`Callable`)

### 泛型数组

**不允许**直接创建参数化类型数组(例如`new List<String>[10]`编译失败)。\
原因：数组在运行时*协变*且会保留元素类型信息(用于抛出`ArrayStoreException`)，但泛型在运行时会*类型擦除*，两者机制冲突会导致类型安全漏洞。

> 无界通配符数组是允许创建的(`new List<?>[10]`合法)，无界通配符在运行时具备可具体化类型特征，不会破坏类型安全。

## 泛型约束

| 约束类型 | 使用场景 | 基本语法 | 备注 |
| - | - | - | - |
| 单一上界 | 声明点 | `T extends <class / interface>` | 约束类或接口都使用`extends`关键字 |
| 多重上界 | 声明点 | `T extends <class> & <interface> & <interface>` | 包含类约束时必须放首位，可以约束多个接口 |
| 上界通配符 | 调用点 | `? extends <class / interface>` | 适合读场景，不能是多重约束 |
| 下界通配符 | 调用点 | `? super <class / interface>` | 适合写场景，不能是多重约束 |

+ 使用场景：
  + 声明点：接口、类、方法定义
  + 调用点：字段、变量、方法参数

> [!NOTE] F-Bounded
> Java具备*F-有界约束*实现能力，相关概念及F#实现请参考文章[F-Bounded Polymorphism](./f-bounded.md)中的相关内容

### 泛型约束的限制

泛型底层采用*类型擦除*(*Type Erasure*)实现，即编译后泛型信息被抹除，替换为上界类型或`Object`，使用泛型时存在以下典型限制。

| 场景 | 示例 | 说明 |
| - | - | - |
| 不能使用基本类型 | `List<int>` | 擦除后转为`Object`，基本类型不继承`Object`，必须用包装类`Integer` |
| 不能实例化类型参数 | `new T()` | 运行时不知道`T`的具体构造函数（需改用 `Class<T>`反射或`Supplier<T>`）|
| 不能用于静态上下文 | `private static T instance;` | 静态成员变量属于类，而泛型类型参数是在实例化对象时才确定的，静态成员方法可以用 |
| 不能使用`instanceof` | `obj instanceof List<String>` | 运行时只存在原始类型`List`，无法判断泛型参数（只能写`obj instanceof List<?>`）|
| 不能捕获泛型异常 | `catch (T e)` | 异常处理机制依赖运行时的精确类型匹配，擦除后无法区分 |

## 可变性

不存在专门的语法声明可变性，但能在调用点体现。\
默认行为遵循不变性(invariance)原则，即`Dog`是`Aniaml`的子类但`List<Dog>`不是`List<Animal>`的子类。\
协变性(covariance)由上界通配符(`? extends T`)体现，即`List<? extends Animal>`可以接收`List<Dog>`或`List<Cat>`，确保安全*读取*，保证获取的对象类型是`Animal`及子类。*父类容器变量可接收子类对象容器实例*。\
逆变性(contravariance)由下界通配符(`? super T`)体现，即`Comparator<? super Dog>`可以接受`Comparator<Dog>`/`Comparator<Animal>`/`Comparator<Object>`，确保安全*写入*(消费)。*父类比较器可用来比较子类对象*。\
这便是PECS原则(Producer Extends, Consumer Super)。
