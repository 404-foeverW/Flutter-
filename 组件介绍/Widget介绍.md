# 概念

- 在Flutter中几乎所有对象都是一个widget。
- 与原生开发中“控件”不同的是，Flutter 中的 widget 的概念更广泛，**它不仅可以表示UI元素，也可以表示一些功能性的组件**如：用于手势检测的 `GestureDetector` 、用于APP主题数据传递的 `Theme` 等等，而原生开发中的控件通常只是指UI元素。
- Flutter 中是**通过 Widget 嵌套 Widget 的方式来构建UI和进行事件处理的**，所以记住，Flutter 中万物皆为Widget。
- 在 Flutter 中， widget 的功能是“**描述一个UI元素的配置信息**”，它就是说， Widget 其实并不是表示最终绘制在设备屏幕上的显示元素。
# Widget类说明
```dart
@immutable // 不可变的
abstract class Widget extends DiagnosticableTree {
  const Widget({ this.key });

  final Key? key;

  @protected
  @factory
  Element createElement();

  @override
  String toStringShort() {
    final String type = objectRuntimeType(this, 'Widget');
    return key == null ? type : '$type-$key';
  }

  @override
  void debugFillProperties(DiagnosticPropertiesBuilder properties) {
    super.debugFillProperties(properties);
    properties.defaultDiagnosticsTreeStyle = DiagnosticsTreeStyle.dense;
  }

  @override
  @nonVirtual
  bool operator ==(Object other) => super == other;

  @override
  @nonVirtual
  int get hashCode => super.hashCode;

  static bool canUpdate(Widget oldWidget, Widget newWidget) {
    return oldWidget.runtimeType == newWidget.runtimeType
        && oldWidget.key == newWidget.key;
  }
  ...
}
```
- `@immutable` 代表 Widget 是不可变的，这会**限制 Widget 中定义的属性（即配置信息）必须是不可变的（final）**。原因是：**Flutter中如果状态发生改变就会重新构建Widget树**，即**重新创建新的 Widget 实例来替换旧的 Widget 实例**，所以允许 Widget 的属性变化是没有意义的，**因为一旦 Widget 自己的属性变了自己就会被替换**。
- DiagnosticableTree即诊断树，主要作用是提供调式信息。
- Key：**类似于 React/Vue 中的`key`**，主要的作用是决定是否在下一次`build`时复用旧的 widget ，**决定的条件在`canUpdate()`方法中**。
- createElement()：Flutter 框架在**构建UI树时**，**会先调用此方法生成对应节点的`Element`对象**。一个 widget 可以对应多个`Element`。该方法为隐式调用的。
- `debugFillProperties(...)` 复写父类的方法，主要是设置诊断树的一些特性。
- `canUpdate(...)`是一个静态方法，它主要用于在 widget 树重新`build`时**判断是否用新的widget对象去更新旧UI树上所对应的Element对象配置，是则更新，不是则重新创建Element**。
# Flutter中的四棵树

Flutter渲染流程:
```mermaid
graph LR
A[widget树] -->|生成| B[Element树] -->|生成| C[Render树] --> |生成| D[Layer树]
```

示例：
```dart
Container( // 一个容器 widget
  color: Colors.blue, // 设置容器背景色
  child: Row( // 可以将子widget沿水平方向排列
    children: [
      Image.network('https://www.example.com/1.png'), // 显示图片的 widget
      const Text('A'),
    ],
  ),
);
```

最终的 Widget树、Element 树、渲染树结构：
![流程示例](../images/2-2.59d95f72.png)
# StatelessWidget
## 1. 简介

继承Widget类，重写了createElement方法。
```dart
@override
StatelessElement createElement() => StatelessElement(this);
```

StatelessWidget一般用于静态内容，其状态不会发生改变，示例代码：
```dart
class Echo extends StatelessWidget  {
  const Echo({
    Key? key,  
    required this.text,
    this.backgroundColor = Colors.grey, //默认为灰色
  }):super(key:key);
    
  final String text;
  final Color backgroundColor;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Container(
        color: backgroundColor,
        child: Text(text),
      ),
    );
  }
}
```
## 2. Context
表示当前 widget 在 widget 树中的**上下文**，**每一个 widget 都会对应一个 context 对象**（因为每一个 widget 都是 widget 树上的一个节点）。
# StatefulWidget
和`StatelessWidget`一样，`StatefulWidget`也是继承自`widget`类，并重写了`createElement()`方法，不同的是返回的`Element` 对象并不相同；另外`StatefulWidget`类中添加了一个新的接口`createState()`。

下面我们看看`StatefulWidget`的类定义：
```dart
abstract class StatefulWidget extends Widget {
  const StatefulWidget({ Key key }) : super(key: key);
    
  @override
  StatefulElement createElement() => StatefulElement(this);
    
  @protected
  State createState();
}
```

- `StatefulElement` 间接继承自`Element`类，与`StatefulWidget`相对应（作为其配置数据）。`StatefulElement`中可能会多次调用`createState()`来创建状态（State）对象。
    
- `createState()` 用于创建和 StatefulWidget 相关的状态，它在StatefulWidget 的生命周期中可能会被多次调用。例如，当一个 StatefulWidget 同时插入到 widget 树的多个位置时，Flutter 框架就会调用该方法为每一个位置生成一个独立的State实例，其实，本质上就是一个`StatefulElement`对应一个State实例。
# State
## 1. 简介
每个StatefulWidget类都有一个对应的State类，用于维护对应StatefulWidget类的状态。State具备状态的长久保存，不会因为widget重新构建而丢掉原有的状态。
State中常用两个属性：
1. widget，表示与该State实例关联的widget实例，由Flutter框架动态设置。每当widget重新构建时都会创建一个新实例，而State会更新widget属性为最新实例。
2. context，StatefulWidget对应的 BuildContext，作用同StatelessWidget 的BuildContext。
## 2. 生命周期
回调函数介绍：

- initState：当 widget 第一次插入到 widget 树时会被调用，对于每一个State对象，Flutter 框架**只会调用一次该回调**，所以，**通常在该回调中做一些一次性的操作，如状态初始化、订阅子树的事件通知等**。
- didChangeDependencies：当State对象的依赖发生变化时会被调用。组件第一次被创建后挂载的时候（包括重创建）也会被调用。
- build：主要用于构建 widget 子树，会在如下场景被调用：
1. 在调用`initState()`之后。
2. 在调用`didUpdateWidget()`之后。
3. 在调用`setState()`之后。
4. 在调用`didChangeDependencies()`之后。
5. 在State对象从树中一个位置移除后（会调用deactivate）又重新插入到树的其他位置之后。
- reassemble：此回调是专门为了开发调试而提供的，在热重载(hot reload)时会被调用，此回调在Release模式下永远不会被调用。
- didUpdateWidget：在 widget 重新构建时，Flutter 框架会调用`widget.canUpdate`来检测 widget 树中同一位置的新旧节点，然后决定是否需要更新，如果`widget.canUpdate`返回`true`则会调用此回调。
- deactivate：当 State 对象从树中**被移除时**，会调用此回调。
- dispose：当 State 对象从树中被**永久移除时调用**；通常在此回调中释放资源。

运行流程：
![流程图](../images/2-5.a59bef97.jpg)
