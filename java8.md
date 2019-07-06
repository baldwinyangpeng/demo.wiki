java8特点：

stream API:
   
   1、支持许多处理数据的并行操作（思路：在多核执行成本高）

向方法传递代码的技巧
   
   1、行为参数化（以前匿名类）
   
   2、函数式编程

java在编程语言的位置：

   1、集成的线程和锁的支持

   2、编译JVM字节码

java8=>更简洁、更易于维护的方式解决问题

流处理：

Stream API:

通过Stream<T>形成复杂的流水线（像数据库查询语句）

把输入不相关部分拿到几个CPU内核上分别执行你的Stream操作流水线

用行为参数化把代码传递给方法

并行与共享的可变数据：

函数式编程基石：没有共享的可变数据，将方法和函数即代码传递给其他方法的能力

java需要演变

Java的一等公民是值，二等公民是方法、类。java8实现方法转变为一等公民。

方法和Lambda作为一等公民

在java8里，你可以使用方法引用：：语法，把isHidden函数传递给listFile方法

Lambda--匿名函数

1、允许（命名）函数成为一等值

2、Lambda--匿名函数

从传递方法到Lambda

filterApple(inventoty,(Apple a) -> a.getweight()>150)


流：

Stream API（内部迭代） 与 collection API 的区别

collection主要是为了存储和访问数据，而Stream则主要用于描述对数据的计算。

默认方法：

default关键字

其他思想：

1、optional<T>
2、匹配模式



