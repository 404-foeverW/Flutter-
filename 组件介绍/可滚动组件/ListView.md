`ListView`是最常用的可滚动组件之一，它可以沿一个方向线性排布所有子组件，并且它也支持列表项懒加载（在需要时才会创建）。ListView自身的高度受父组件的约束的影响。
# 1. 默认构造函数
会一次性将children中的子组件传给ListView，但加载形式仍为按需加载。
```dart
ListView({
  ...  
  //可滚动widget公共参数
  Axis scrollDirection = Axis.vertical,
  bool reverse = false,
  ScrollController? controller,
  bool? primary,
  ScrollPhysics? physics,
  EdgeInsetsGeometry? padding,
  
  //ListView各个构造函数的共同参数  
  double? itemExtent,
  Widget? prototypeItem, //列表项原型，后面解释
  bool shrinkWrap = false,
  bool addAutomaticKeepAlives = true,
  bool addRepaintBoundaries = true,
  double? cacheExtent, // 预渲染区域长度
    
  //子widget列表
  List<Widget> children = const <Widget>[],
})
```

## 相关属性
| 类型                                            | 可选参数                    | 含义                                                              |
| --------------------------------------------- | ----------------------- | --------------------------------------------------------------- |
| Key?                                          | key                     | 控件的唯一标识符                                                        |
| Axis                                          | scrollDirection         | 滚动的方向（默认为 vertical 垂直滚动）                                        |
| bool                                          | reverse                 | 是否反转滚动方向（默认为 false）                                             |
| ScrollController?                             | controller              | 控制滚动行为并监听滚动位置的控制器                                               |
| bool?                                         | primary                 | 是否与此控件的主滚动控制器关联（默认根据条件推断）                                       |
| ScrollPhysics?                                | physics                 | 滚动的物理特性（如弹性边界、固定边界等）                                            |
| bool                                          | shrinkWrap              | 是否根据子控件的总大小确定自身尺寸（默认为 false）                                    |
| EdgeInsetsGeometry?                           | padding                 | 列表内部的内边距                                                        |
| double?                                       | itemExtent              | 子控件在滚动方向上固定占用空间大小（设置可提升滚动性能）。垂直方向，则代表子组件的高度，水平方向，则代表子组件的宽度。     |
| double Function(int, SliverLayoutDimensions)? | itemExtentBuilder       | 根据索引和布局维度动态计算子控件占用空间的回调                                         |
| Widget?                                       | prototypeItem           | 作为原型用于测量所有子控件大小的控件注意，`itemExtent` 和`prototypeItem` 互斥，不能同时指定它们。 |
| bool                                          | addAutomaticKeepAlives  | 是否自动为子控件添加保活机制（默认为 true）                                        |
| bool                                          | addRepaintBoundaries    | 是否自动为子控件添加重绘边界（默认为 true）                                        |
| bool                                          | addSemanticIndexes      | 是否自动为子控件添加无障碍语义索引（默认为 true）                                     |
| double?                                       | cacheExtent             | 视口可见区域前后的缓存区域大小                                                 |
| ScrollCacheExtent?                            | scrollCacheExtent       | 滚动缓存区域的具体配置                                                     |
| List<Widget>                                  | children                | 排列在列表中的子控件列表（默认为空数组）                                            |
| int?                                          | semanticChildCount      | 用于无障碍辅助功能的子控件数量                                                 |
| DragStartBehavior                             | dragStartBehavior       | 拖拽手势开始的行为方式（默认为 start）                                          |
| ScrollViewKeyboardDismissBehavior?            | keyboardDismissBehavior | 拖动滚动视图时键盘的关闭行为                                                  |
| String?                                       | restorationId           | 用于状态恢复的唯一标识符                                                    |
| Clip                                          | clipBehavior            | 子控件内容溢出时的裁剪行为（默认为 hardEdge）                                     |
| HitTestBehavior                               | hitTestBehavior         | 命中测试的行为方式（默认为 opaque）                                           |
# 2. ListView.builder
适合列表项比较多或者列表项不确定的情况。
```dart
ListView.builder({
  // ListView公共参数已省略  
  ...
  required IndexedWidgetBuilder itemBuilder,
  int itemCount,
  ...
})
```
## 相关属性
| 类型                                  | 必选参数        | 含义                     |
| ----------------------------------- | ----------- | ---------------------- |
| Widget? Function(BuildContext, int) | itemBuilder | 根据构建上下文和索引动态构建子控件的回调函数 |

| 类型                                            | 可选参数                    | 含义                                  |
| --------------------------------------------- | ----------------------- | ----------------------------------- |
| Key?                                          | key                     | 控件的唯一标识符                            |
| Axis                                          | scrollDirection         | 滚动的方向（默认为 vertical 垂直滚动）            |
| bool                                          | reverse                 | 是否反转滚动方向（默认为 false）                 |
| ScrollController?                             | controller              | 控制滚动行为并监听滚动位置的控制器                   |
| bool?                                         | primary                 | 是否与此控件的主滚动控制器关联（默认根据条件推断）           |
| ScrollPhysics?                                | physics                 | 滚动的物理特性（如弹性边界、固定边界等）                |
| bool                                          | shrinkWrap              | 是否根据子控件的总大小确定自身尺寸（默认为 false）        |
| EdgeInsetsGeometry?                           | padding                 | 列表内部的内边距                            |
| double?                                       | itemExtent              | 子控件的固定占用空间大小（设置可提升滚动性能）             |
| double Function(int, SliverLayoutDimensions)? | itemExtentBuilder       | 根据索引和布局维度动态计算子控件占用空间的回调             |
| Widget?                                       | prototypeItem           | 作为原型用于测量所有子控件大小的控件                  |
| int? Function(Key)?                           | findChildIndexCallback  | 根据子控件的 Key 反向查找其对应索引的回调（用于优化重排时的性能） |
| int?                                          | itemCount               | 子控件的总数量(若不设置，则表示无限个)                |
| bool                                          | addAutomaticKeepAlives  | 是否自动为子控件添加保活机制（默认为 true）            |
| bool                                          | addRepaintBoundaries    | 是否自动为子控件添加重绘边界（默认为 true）            |
| bool                                          | addSemanticIndexes      | 是否自动为子控件添加无障碍语义索引（默认为 true）         |
| double?                                       | cacheExtent             | 视口可见区域前后的缓存区域大小                     |
| ScrollCacheExtent?                            | scrollCacheExtent       | 滚动缓存区域的具体配置                         |
| int?                                          | semanticChildCount      | 用于无障碍辅助功能的子控件数量                     |
| DragStartBehavior                             | dragStartBehavior       | 拖拽手势开始的行为方式（默认为 start）              |
| ScrollViewKeyboardDismissBehavior?            | keyboardDismissBehavior | 拖动滚动视图时键盘的关闭行为                      |
| String?                                       | restorationId           | 用于状态恢复的唯一标识符                        |
| Clip                                          | clipBehavior            | 子控件内容溢出时的裁剪行为（默认为 hardEdge）         |
| HitTestBehavior                               | hitTestBehavior         | 命中测试的行为方式（默认为 opaque）               |
# 3. ListView.separated
可以在生成的列表项之间添加一个分割组件，它比`ListView.builder`多了一个`separatorBuilder`参数，该参数是一个分割组件生成器。
## 相关属性
|类型|必选参数|含义|
|---|---|---|
|Widget? Function(BuildContext, int)|itemBuilder|根据构建上下文和索引动态构建列表项子控件的回调函数|
|Widget Function(BuildContext, int)|separatorBuilder|根据构建上下文和索引动态构建列表项之间分隔符的回调函数|
|int|itemCount|列表项的总数量|

| 类型                                 | 可选参数                    | 含义                                  |
| ---------------------------------- | ----------------------- | ----------------------------------- |
| Key?                               | key                     | 控件的唯一标识符                            |
| Axis                               | scrollDirection         | 滚动的方向（默认为 vertical 垂直滚动）            |
| bool                               | reverse                 | 是否反转滚动方向（默认为 false）                 |
| ScrollController?                  | controller              | 控制滚动行为并监听滚动位置的控制器                   |
| bool?                              | primary                 | 是否与此控件的主滚动控制器关联（默认根据条件推断）           |
| ScrollPhysics?                     | physics                 | 滚动的物理特性（如弹性边界、固定边界等）                |
| bool                               | shrinkWrap              | 是否根据子控件的总大小确定自身尺寸（默认为 false）        |
| EdgeInsetsGeometry?                | padding                 | 列表内部的内边距                            |
| int? Function(Key)?                | findChildIndexCallback  | 根据子控件的 Key 反向查找其对应索引的回调（用于优化重排时的性能） |
| int? Function(Key)?                | findItemIndexCallback   | 根据子控件的 Key 反向查找其对应项索引的回调            |
| bool                               | addAutomaticKeepAlives  | 是否自动为子控件添加保活机制（默认为 true）            |
| bool                               | addRepaintBoundaries    | 是否自动为子控件添加重绘边界（默认为 true）            |
| bool                               | addSemanticIndexes      | 是否自动为子控件添加无障碍语义索引（默认为 true）         |
| double?                            | cacheExtent             | 视口可见区域前后的缓存区域大小                     |
| ScrollCacheExtent?                 | scrollCacheExtent       | 滚动缓存区域的具体配置                         |
| DragStartBehavior                  | dragStartBehavior       | 拖拽手势开始的行为方式（默认为 start）              |
| ScrollViewKeyboardDismissBehavior? | keyboardDismissBehavior | 拖动滚动视图时键盘的关闭行为                      |
| String?                            | restorationId           | 用于状态恢复的唯一标识符                        |
| Clip                               | clipBehavior            | 子控件内容溢出时的裁剪行为（默认为 hardEdge）         |
| HitTestBehavior                    | hitTestBehavior         | 命中测试的行为方式（默认为 opaque）               |
# 4. ListView 原理

ListView 内部组合了 Scrollable、Viewport 和 Sliver，需要注意：

1. ListView 中的**列表项组件都是 RenderBox**，**并不是 Sliver**， 这个一定要注意。
2. 一个 ListView 中**只有一个Sliver**，对列表项进行按需加载的逻辑是 Sliver 中实现的。
3. ListView 的 Sliver 默认是 SliverList，如果指定了 `itemExtent` ，则会使用 SliverFixedExtentList；如果 `prototypeItem` 属性不为空，则会使用 SliverPrototypeExtentList，无论是是哪个，都实现了子组件的按需加载模型。