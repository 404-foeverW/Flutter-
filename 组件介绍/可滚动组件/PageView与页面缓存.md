# PageView
一个可以通过滑动(左右或上下)进行内容切换的组件，通常用于页面切换和 Tab 布局。
## 相关属性
| 类型                  | 可选参数                   | 含义                                   |
| ------------------- | ---------------------- | ------------------------------------ |
| Key?                | key                    | 控件的唯一标识符                             |
| bool                | padEnds                | 是否在首尾两页添加内边距使其居中显示（默认为 true）         |
| void Function(int)? | onPageChanged          | 当前显示页面发生改变时的回调函数（参数为当前页面的索引）         |
| ScrollCacheExtent?  | scrollCacheExtent      | 滚动缓存区域的具体配置                          |
| bool                | allowImplicitScrolling | 是否允许隐式滚动（用于无障碍辅助功能中的跨页面滑动，默认为 false） |
| Axis                | scrollDirection        | 滚动的方向（默认为 horizontal 水平滚动）           |
| bool                | reverse                | 是否反转滚动方向（默认为 false）                  |
| PageController?     | controller             | 控制页面滚动行为和监听位置的控制器                    |
| ScrollPhysics?      | physics                | 滚动的物理特性（如弹性边界、固定边界等）                 |
| bool                | pageSnapping           | 是否启用页面吸附效果（滚动结束时自动对齐到页面边界，默认为 true）  |
| List<Widget>        | children               | 排列在页面视图中的子控件列表（默认为空数组）               |
| DragStartBehavior   | dragStartBehavior      | 拖拽手势开始的行为方式（默认为 start）               |
| String?             | restorationId          | 用于状态恢复的唯一标识符                         |
| Clip                | clipBehavior           | 子控件内容溢出时的裁剪行为（默认为 hardEdge）          |
| HitTestBehavior     | hitTestBehavior        | 命中测试的行为方式（默认为 opaque）                |
| ScrollBehavior?     | scrollBehavior         | 描述滚动行为的配置（覆盖默认的平台滚动行为）               |
# 页面缓存
在PageView组件中无法选择`cacheExtent`属性，无法设置预渲染和缓存区域，但可以通过设置allowImplicitScrolling为true来确认cacheExtent的值为1还是0，再通过scrollCacheExtent设置viewport，以此完成当前滑动方向下的页面预渲染和缓存。
```dart
// 源码
PageView({
    super.key,
    this.scrollDirection = Axis.horizontal,
    this.reverse = false,
    this.controller,
    this.physics,
    this.pageSnapping = true,
    this.onPageChanged,
    List<Widget> children = const <Widget>[],
    this.dragStartBehavior = DragStartBehavior.start,
    this.allowImplicitScrolling = false,
    ScrollCacheExtent? scrollCacheExtent,
    this.restorationId,
    this.clipBehavior = Clip.hardEdge,
    this.hitTestBehavior = HitTestBehavior.opaque,
    this.scrollBehavior,
    this.padEnds = true,
  }) : assert(
         scrollCacheExtent == null || (scrollCacheExtent.value > 0.0) == allowImplicitScrolling,
         'scrollCacheExtent and allowImplicitScrolling must be consistent: '
         'scrollCacheExtent must be greater than 0.0 when allowImplicitScrolling is true, '
         'and must be 0.0 when allowImplicitScrolling is false.',
       ),
       scrollCacheExtent =
           scrollCacheExtent ?? ScrollCacheExtent.viewport(allowImplicitScrolling ? 1.0 : 0.0),
       childrenDelegate = SliverChildListDelegate(children);
 
```