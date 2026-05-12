# OCCI 核心

OCCI 模型中的基本元素是`Resource`（资源）。`Links`（链接）定义了`Resources`之间的关联关系。`Resources`和`Links`都派生自一个名为`Entity`（实体）的抽象类。由于它们源自同一个抽象类，`Resources`和`Links`共享了`Entities`的特性（图 11-3）。

![图片](img/9781430241102_Fig11-03.jpg)

**图 11-3.** 资源是 OCCI 核心数据模型的基础。

## 实体

抽象类`Entity`是`Resources`和`Links`的公共基类。其他几个 OCCI 类与`Entities`相关联：`Kinds`（种类）、`Mixins`（混入）和`Actions`（操作）。由于`Entity`是它们的抽象父类，`Resources`和`Links`都从`Entity`继承了与这些类的连接关系。

## 种类

`Kinds`定义了`Entity`类后代实体的类型。`Entity`后代（无论是`Resource`还是`Link`）所特有的属性都来源于`Kind`类。例如，如果`Kind`是`Computer`（计算机），它可能有一个属性来指示内存容量。而软件类型的`Kind`很可能就没有这样的属性。一个`Resource`必须与且仅与一个`Kind`相关联。

在 OCCI 结构中，`Kind`是特定类型信息的存储库。资源的属性并非在资源自身的描述中指定。将`Kind`与`Resource`分离是一种优雅高效的模型，无疑将提升 OCCI 模型的灵活性。

## 混入

OCCI 的另一个概念是`Mixin`。`Mixins`用于向`Entity`的后代实体注入功能。就像 Java 中的接口一样，`Mixins`提供了多重继承的一些好处，同时又避免了完全多重继承有时会带来的混乱复杂性。Java 接口定义了一组可以作为整体添加到任何类中的方法。所有包含相同接口的类都拥有一组完全相同的方法集，并且可以以完全相同的方式调用这些方法。一个单一的 OCCI 类可以共享多个`Mixins`，而无需从多个父类正式继承`Mixin`。

例如，建模者可能会定义一个速度控制接口，该接口包含用于逐渐加速、保持恒定速度以及受控减速的方法。建模者可以将该速度控制接口应用于喷气式客机、汽车和厨房搅拌机，这使得飞行员学习驾驶汽车和调制青柠代基里酒变得更加容易。同样地，一个“关闭”`Mixin`可以通过一组相同的调用命令来关闭计算机和路由器。`Mixins`与 Java 接口略有不同，因为 Java 接口中的方法是抽象的——它们需要为每个包含该接口的类进行实现。而`Mixins`拥有自己的实现，并非抽象，尽管它们总是作为另一个类的一部分来实现。

例如，OCCI 标准的基础设施文档描述了 IP 网络`Mixin`，它包含了诸如 IP 网络地址和网关地址之类的属性。该`Mixin`提供了 IP 网络属性的统一定义，可用于构建其他具有 IP 网络属性的资源。

## 操作

`Actions`是 OCCI 中的动词，代表可以在资源上执行的操作。前面提到的针对计算机和路由器的关闭操作，就是`Actions`可以与`Mixins`和`Kinds`相关联的例子。

## 类别

最后一个 OCCI 结构是`Category`（类别）。`Category`将`Kinds`、`Mixins`和`Actions`整合到一个实体中。一个`Entity`（可以是`Resource`或`Link`）的`Category`决定了它的`Kind`、`Mixins`和`Actions`。因此，`Category`将一个`Resource`的所有特性整合到一个统一的包中。

