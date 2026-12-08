# CustomScrollView
 
 一个**完整**的可滚动组件(比如：ListView、GridView、PageView)，它们都包括Scrollable 、 Viewport 和 Sliver，这些组件都具备独立性，也就是滑动效果互不干涉。为了使页面中的多个可滚动组件合成一个整体(统一处理指定滑动方向的滑动事件)，共用同一个滚动体，分享同一个滚动位置，flutter提供了CustomScrollView解决这个问题。

`CustomScrollView` 的主要功能是提供一个公共的 Scrollable 和 Viewport，来组合多个 Sliver。

**注意：如果 CustomScrollView 有孩子也是一个完整的可滚动组件且它们的滑动方向一致，则 CustomScrollView 不能正常工作(将可滚动子组件的参数shrinkWrap设为true，可解决报错，但无法解决滚动事件被可滚动子组件拦截问题)**。
## 相关属性
| 类型                                 | 可选参数                    | 含义                                 |
| ---------------------------------- | ----------------------- | ---------------------------------- |
| Key?                               | key                     | 控件的唯一标识符                           |
| Axis                               | scrollDirection         | 滚动的方向（默认为 vertical 垂直滚动）           |
| bool                               | reverse                 | 是否反转滚动方向（默认为 false）                |
| ScrollController?                  | controller              | 控制滚动行为并监听滚动位置的控制器                  |
| List`<Widget>`                     | slivers                 | 排列在自定义滚动视图中的 Sliver 子控件列表（默认为空数组）  |
| double?                            | cacheExtent             | 视口可见区域前后的缓存区域大小                    |
| ScrollCacheExtent?                 | scrollCacheExtent       | 滚动缓存区域的具体配置                        |
| bool                               | shrinkWrap              | 是否根据子控件的总大小确定自身尺寸（默认为 false）       |
| bool?                              | primary                 | 是否与此控件的主滚动控制器关联（默认根据条件推断）          |
| ScrollPhysics?                     | physics                 | 滚动的物理特性（如弹性边界、固定边界等）               |
| ScrollBehavior?                    | scrollBehavior          | 描述滚动行为的配置（覆盖默认的平台滚动行为）             |
| Key?                               | center                  | 视口中心子控件的 key（用于双向滚动列表确定中心位置）       |
| double                             | anchor                  | 视口的锚点位置比例（0.0 为顶部，1.0 为底部，默认为 0.0） |
| SliverPaintOrder                   | paintOrder              | 子控件的绘制顺序（默认为 firstIsTop）           |
| int?                               | semanticChildCount      | 用于无障碍辅助功能的子控件数量                    |
| DragStartBehavior                  | dragStartBehavior       | 拖拽手势开始的行为方式（默认为 start）             |
| ScrollViewKeyboardDismissBehavior? | keyboardDismissBehavior | 拖动滚动视图时键盘的关闭行为                     |
| String?                            | restorationId           | 用于状态恢复的唯一标识符                       |
| Clip                               | clipBehavior            | 子控件内容溢出时的裁剪行为（默认为 hardEdge）        |
| HitTestBehavior                    | hitTestBehavior         | 命中测试的行为方式（默认为 opaque）              |

## ## Flutter 中常用的 Sliver
可滚动组件对应的Sliver：

| Sliver名称                  | 功能                | 对应的可滚动组件                     |
| ------------------------- | ----------------- | ---------------------------- |
| SliverList                | 列表                | ListView                     |
| SliverFixedExtentList     | 高度固定的列表           | ListView，指定`itemExtent`时     |
| SliverAnimatedList        | 添加/删除列表项可以执行动画    | AnimatedList                 |
| SliverGrid                | 网格                | GridView                     |
| SliverPrototypeExtentList | 根据原型生成高度固定的列表     | ListView，指定`prototypeItem` 时 |
| SliverFillViewport        | 包含多个子组件，每个都可以填满屏幕 | PageView                     |
盒子模型对应的Sliver：

| Sliver名称                       | 对应 RenderBox       |
| ------------------------------ | ------------------ |
| SliverPadding                  | Padding            |
| SliverVisibility、SliverOpacity | Visibility、Opacity |
| SliverFadeTransition           | FadeTransition     |
| SliverLayoutBuilder            | LayoutBuilder      |
其他常用的 Sliver：

| Sliver名称               | 说明                                     |
| ---------------------- | -------------------------------------- |
| SliverAppBar           | 对应 AppBar，主要是为了在 CustomScrollView 中使用。 |
| SliverToBoxAdapter     | 一个适配器，可以将 RenderBox 适配为 Sliver         |
| SliverPersistentHeader | 滑动到顶部时可以固定住                            |
## SliverToBoxAdapter
一个适配器，解决没有对应Sliver组件的组件在CustomScrollView使用问题，会将组件转化为一个Sliver。
### 相关属性
| 类型      | 可选参数  | 含义                             |
| ------- | ----- | ------------------------------ |
| Key?    | key   | 控件的唯一标识符                       |
| Widget? | child | 需要放入 Sliver 滚动视图中的RenderBox 控件 |
## SliverPersistentHeader
当滑动到 CustomScrollView 的顶部时，可以将组件固定在顶部。
### 相关属性
| 类型                             | 必选参数     | 含义              |
| ------------------------------ | -------- | --------------- |
| SliverPersistentHeaderDelegate | delegate | 用于构建持久化头部的代理配置类 |

| 类型   | 可选参数     | 含义                                                       |
| ---- | -------- | -------------------------------------------------------- |
| Key? | key      | 控件的唯一标识符                                                 |
| bool | pinned   | 是否固定在滚动视图的顶部（默认为 false）                                  |
| bool | floating | 是否在向下滑动时立即显示在顶部（浮动效果，默认为 false），如果页面中存在SliverAppBar会被遮挡。 |
### SliverPersistentHeaderDelegate抽象类
```dart
abstract class SliverPersistentHeaderDelegate {

  // header 最大高度；pined为 true 时，当 header 刚刚固定到顶部时高度为最大高度。
  double get maxExtent;
  
  // header 的最小高度；pined为true时，当header固定到顶部，用户继续往上滑动时，header
  // 的高度会随着用户继续上滑从 maxExtent 逐渐减小到 minExtent
  double get minExtent;

  // 构建 header。
  // shrinkOffset取值范围[minExtent,maxExtent],当header刚刚到达顶部时，shrinkOffset 值为minExtent，
  // 如果用户继续向上滑动列表，shrinkOffset的值会随着用户滑动的偏移减小，直到减到minExtent时。
  //
  // overlapsContent：SliverPersistentHeader与其他内容是否重叠，一般不建议使用，在使用时一定要小心。
  Widget build(BuildContext context, double shrinkOffset, bool overlapsContent);
  
  // header 是否需要重新构建；通常当父级的 StatefulWidget 更新状态时会触发。
  // 一般来说只有当 Delegate 的配置发生变化时，应该返回false，比如新旧的 minExtent、maxExtent
  // 等其他配置不同时需要返回 true，其余情况返回 false 即可。
  bool shouldRebuild(covariant SliverPersistentHeaderDelegate oldDelegate);

  // 下面这几个属性是SliverPersistentHeader在SliverAppBar中时实现floating、snap 
  // 效果时会用到，平时开发过程很少使用到。
  TickerProvider? get vsync => null;
  FloatingHeaderSnapConfiguration? get snapConfiguration => null;
  OverScrollHeaderStretchConfiguration? get stretchConfiguration => null;
  PersistentHeaderShowOnScreenConfiguration? get showOnScreenConfiguration => null;

}
```
# 自定义 Sliver
