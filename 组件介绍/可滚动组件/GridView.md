实现了网格布局的组件。
# 默认构造函数
## 相关属性
| 类型                 | 必选参数         | 含义                       |
| ------------------ | ------------ | ------------------------ |
| SliverGridDelegate | gridDelegate | 控制网格子控件布局的代理（如设置列数、宽高比等） |

|类型|可选参数|含义|
|---|---|---|
|Key?|key|控件的唯一标识符|
|Axis|scrollDirection|滚动的方向（默认为 vertical 垂直滚动）|
|bool|reverse|是否反转滚动方向（默认为 false）|
|ScrollController?|controller|控制滚动行为并监听滚动位置的控制器|
|bool?|primary|是否与此控件的主滚动控制器关联（默认根据条件推断）|
|ScrollPhysics?|physics|滚动的物理特性（如弹性边界、固定边界等）|
|bool|shrinkWrap|是否根据子控件的总大小确定自身尺寸（默认为 false）|
|EdgeInsetsGeometry?|padding|网格内部的内边距|
|bool|addAutomaticKeepAlives|是否自动为子控件添加保活机制（默认为 true）|
|bool|addRepaintBoundaries|是否自动为子控件添加重绘边界（默认为 true）|
|bool|addSemanticIndexes|是否自动为子控件添加无障碍语义索引（默认为 true）|
|double?|cacheExtent|视口可见区域前后的缓存区域大小|
|ScrollCacheExtent?|scrollCacheExtent|滚动缓存区域的具体配置|
|List<Widget>|children|排列在网格中的子控件列表（默认为空数组）|
|int?|semanticChildCount|用于无障碍辅助功能的子控件数量|
|DragStartBehavior|dragStartBehavior|拖拽手势开始的行为方式（默认为 start）|
|Clip|clipBehavior|子控件内容溢出时的裁剪行为（默认为 hardEdge）|
|ScrollViewKeyboardDismissBehavior?|keyboardDismissBehavior|拖动滚动视图时键盘的关闭行为|
|String?|restorationId|用于状态恢复的唯一标识符|
|HitTestBehavior|hitTestBehavior|命中测试的行为方式（默认为 opaque）|
## SliverGridDelegate
一个抽象类，定义了`GridView` Layout相关接口，子类需要通过实现它们来实现具体的布局算法。Flutter中提供了两个`SliverGridDelegate`的子类`SliverGridDelegateWithFixedCrossAxisCount`和`SliverGridDelegateWithMaxCrossAxisExtent`。
### SliverGridDelegateWithFixedCrossAxisCount
该子类实现了一个横轴为固定数量子元素的layout算法。
#### 相关属性
|类型|必选参数|含义|
|---|---|---|
|int|crossAxisCount|网格交叉轴（通常为水平方向）上的列数|

| 类型      | 可选参数             | 含义                                                                                      |
| ------- | ---------------- | --------------------------------------------------------------------------------------- |
| double  | mainAxisSpacing  | 主轴方向上子控件之间的间距（默认为 0.0）                                                                  |
| double  | crossAxisSpacing | 交叉轴方向上子控件之间的间距（默认为 0.0）                                                                 |
| double  | childAspectRatio | 子元素在横轴长度和主轴长度的比例。由于`crossAxisCount`指定后，子元素横轴长度就确定了，然后通过此参数值就可以确定子元素在主轴的长度(默认为1，显示为正方形)。 |
| double? | mainAxisExtent   | 子控件在主轴方向上的固定大小（如果不为 null，则覆盖 childAspectRatio 的计算）                                      |
### SliverGridDelegateWithMaxCrossAxisExtent
该子类实现了一个横轴子元素为固定最大长度的layout算法。
#### 相关属性
|类型|必选参数|含义|
|---|---|---|
|double|maxCrossAxisExtent|交叉轴方向上单个子控件的最大占用空间|

| 类型      | 可选参数             | 含义                                                                                      |
| ------- | ---------------- | --------------------------------------------------------------------------------------- |
| double  | mainAxisSpacing  | 主轴方向上子控件之间的间距（默认为 0.0）                                                                  |
| double  | crossAxisSpacing | 交叉轴方向上子控件之间的间距（默认为 0.0）                                                                 |
| double  | childAspectRatio | 子元素在横轴长度和主轴长度的比例。由于`crossAxisCount`指定后，子元素横轴长度就确定了，然后通过此参数值就可以确定子元素在主轴的长度(默认为1，显示为正方形)。 |
| double? | mainAxisExtent   | 子控件在主轴方向上的固定大小（如果不为 null，则覆盖 childAspectRatio 的计算）                                      |
# GridView.count
`GridView.count`构造函数内部使用了`SliverGridDelegateWithFixedCrossAxisCount`，我们通过它可以快速的创建横轴固定数量子元素的`GridView`。
## 相关属性
|类型|必选参数|含义|
|---|---|---|
|int|crossAxisCount|网格交叉轴（通常为水平方向）上的列数|

| 类型                                 | 可选参数                    | 含义                                                 |
| ---------------------------------- | ----------------------- | -------------------------------------------------- |
| Key?                               | key                     | 控件的唯一标识符                                           |
| Axis                               | scrollDirection         | 滚动的方向（默认为 vertical 垂直滚动）                           |
| bool                               | reverse                 | 是否反转滚动方向（默认为 false）                                |
| ScrollController?                  | controller              | 控制滚动行为并监听滚动位置的控制器                                  |
| bool?                              | primary                 | 是否与此控件的主滚动控制器关联（默认根据条件推断）                          |
| ScrollPhysics?                     | physics                 | 滚动的物理特性（如弹性边界、固定边界等）                               |
| bool                               | shrinkWrap              | 是否根据子控件的总大小确定自身尺寸（默认为 false）                       |
| EdgeInsetsGeometry?                | padding                 | 网格内部的内边距                                           |
| double                             | mainAxisSpacing         | 主轴方向上子控件之间的间距（默认为 0.0）                             |
| double                             | crossAxisSpacing        | 交叉轴方向上子控件之间的间距（默认为 0.0）                            |
| double                             | childAspectRatio        | 子控件的宽高比例（默认为 1.0，即正方形）                             |
| double?                            | mainAxisExtent          | 子控件在主轴方向上的固定大小（如果不为 null，则覆盖 childAspectRatio 的计算） |
| bool                               | addAutomaticKeepAlives  | 是否自动为子控件添加保活机制（默认为 true）                           |
| bool                               | addRepaintBoundaries    | 是否自动为子控件添加重绘边界（默认为 true）                           |
| bool                               | addSemanticIndexes      | 是否自动为子控件添加无障碍语义索引（默认为 true）                        |
| double?                            | cacheExtent             | 视口可见区域前后的缓存区域大小                                    |
| ScrollCacheExtent?                 | scrollCacheExtent       | 滚动缓存区域的具体配置                                        |
| List<Widget>                       | children                | 排列在网格中的子控件列表（默认为空数组）                               |
| int?                               | semanticChildCount      | 用于无障碍辅助功能的子控件数量                                    |
| DragStartBehavior                  | dragStartBehavior       | 拖拽手势开始的行为方式（默认为 start）                             |
| ScrollViewKeyboardDismissBehavior? | keyboardDismissBehavior | 拖动滚动视图时键盘的关闭行为                                     |
| String?                            | restorationId           | 用于状态恢复的唯一标识符                                       |
| Clip                               | clipBehavior            | 子控件内容溢出时的裁剪行为（默认为 hardEdge）                        |
| HitTestBehavior                    | hitTestBehavior         | 命中测试的行为方式（默认为 opaque）                              |
# GridView.extent
GridView.extent构造函数内部使用了SliverGridDelegateWithMaxCrossAxisExtent，我们通过它可以快速的创建横轴子元素为固定最大长度的GridView。
## 相关属性
|类型|必选参数|含义|
|---|---|---|
|double|maxCrossAxisExtent|交叉轴方向上单个子控件的最大占用空间|

|类型|可选参数|含义|
|---|---|---|
|Key?|key|控件的唯一标识符|
|Axis|scrollDirection|滚动的方向（默认为 vertical 垂直滚动）|
|bool|reverse|是否反转滚动方向（默认为 false）|
|ScrollController?|controller|控制滚动行为并监听滚动位置的控制器|
|bool?|primary|是否与此控件的主滚动控制器关联（默认根据条件推断）|
|ScrollPhysics?|physics|滚动的物理特性（如弹性边界、固定边界等）|
|bool|shrinkWrap|是否根据子控件的总大小确定自身尺寸（默认为 false）|
|EdgeInsetsGeometry?|padding|网格内部的内边距|
|double|mainAxisSpacing|主轴方向上子控件之间的间距（默认为 0.0）|
|double|crossAxisSpacing|交叉轴方向上子控件之间的间距（默认为 0.0）|
|double|childAspectRatio|子控件的宽高比例（默认为 1.0，即正方形）|
|double?|mainAxisExtent|子控件在主轴方向上的固定大小（如果不为 null，则覆盖 childAspectRatio 的计算）|
|bool|addAutomaticKeepAlives|是否自动为子控件添加保活机制（默认为 true）|
|bool|addRepaintBoundaries|是否自动为子控件添加重绘边界（默认为 true）|
|bool|addSemanticIndexes|是否自动为子控件添加无障碍语义索引（默认为 true）|
|double?|cacheExtent|视口可见区域前后的缓存区域大小|
|ScrollCacheExtent?|scrollCacheExtent|滚动缓存区域的具体配置|
|List<Widget>|children|排列在网格中的子控件列表（默认为空数组）|
|int?|semanticChildCount|用于无障碍辅助功能的子控件数量|
|DragStartBehavior|dragStartBehavior|拖拽手势开始的行为方式（默认为 start）|
|ScrollViewKeyboardDismissBehavior?|keyboardDismissBehavior|拖动滚动视图时键盘的关闭行为|
|String?|restorationId|用于状态恢复的唯一标识符|
|Clip|clipBehavior|子控件内容溢出时的裁剪行为（默认为 hardEdge）|
|HitTestBehavior|hitTestBehavior|命中测试的行为方式（默认为 opaque）|
# GridView.builder
前面几种方案都是指定一个widget数组作为其子元素并提前将所有的子widget构建好，所以只适用于子widget数量比较少时，当子widget比较多时，我们可以通过`GridView.builder`来动态创建子widget。
## 相关属性
| 类型                                  | 必选参数         | 含义                       |
| ----------------------------------- | ------------ | ------------------------ |
| SliverGridDelegate                  | gridDelegate | 控制网格子控件布局的代理（如设置列数、宽高比等） |
| Widget? Function(BuildContext, int) | itemBuilder  | 根据构建上下文和索引动态构建子控件的回调函数   |

|类型|可选参数|含义|
|---|---|---|
|Key?|key|控件的唯一标识符|
|Axis|scrollDirection|滚动的方向（默认为 vertical 垂直滚动）|
|bool|reverse|是否反转滚动方向（默认为 false）|
|ScrollController?|controller|控制滚动行为并监听滚动位置的控制器|
|bool?|primary|是否与此控件的主滚动控制器关联（默认根据条件推断）|
|ScrollPhysics?|physics|滚动的物理特性（如弹性边界、固定边界等）|
|bool|shrinkWrap|是否根据子控件的总大小确定自身尺寸（默认为 false）|
|EdgeInsetsGeometry?|padding|网格内部的内边距|
|int? Function(Key)?|findChildIndexCallback|根据子控件的 Key 反向查找其对应索引的回调（用于优化重排时的性能）|
|int?|itemCount|子控件的总数量|
|bool|addAutomaticKeepAlives|是否自动为子控件添加保活机制（默认为 true）|
|bool|addRepaintBoundaries|是否自动为子控件添加重绘边界（默认为 true）|
|bool|addSemanticIndexes|是否自动为子控件添加无障碍语义索引（默认为 true）|
|double?|cacheExtent|视口可见区域前后的缓存区域大小|
|ScrollCacheExtent?|scrollCacheExtent|滚动缓存区域的具体配置|
|int?|semanticChildCount|用于无障碍辅助功能的子控件数量|
|DragStartBehavior|dragStartBehavior|拖拽手势开始的行为方式（默认为 start）|
|ScrollViewKeyboardDismissBehavior?|keyboardDismissBehavior|拖动滚动视图时键盘的关闭行为|
|String?|restorationId|用于状态恢复的唯一标识符|
|Clip|clipBehavior|子控件内容溢出时的裁剪行为（默认为 hardEdge）|
|HitTestBehavior|hitTestBehavior|命中测试的行为方式（默认为 opaque）|