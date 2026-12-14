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
## SliverAppBar
SliverAppBar 是 AppBar 的Sliver 版，大多数参数都相同。
### 相关属性
| 类型                       | 可选参数                      | 含义                                   |
| ------------------------ | ------------------------- | ------------------------------------ |
| Key?                     | key                       | 控件的唯一标识符                             |
| Widget?                  | leading                   | 左侧前置控件（通常为返回按钮或菜单按钮）                 |
| bool                     | automaticallyImplyLeading | 是否根据路由情况自动推断并添加 leading 控件（默认为 true） |
| bool                     | pinned                    | 是否固定在滚动视图的顶部（默认为 false）              |
| bool                     | floating                  | 是否在向下滑动时立即浮动显示（默认为 false）            |
| bool                     | snap                      | 是否在浮动状态下快速吸附展开或收起（默认为 false）         |
| double?                  | titleSpacing              | 标题周围的间距（默认为 16.0）                    |
| bool?                    | centerTitle               | 标题是否居中显示                             |
| Widget?                  | title                     | 中间标题控件                               |
| List<Widget>?            | actions                   | 右侧操作按钮控件列表                           |
| bool                     | automaticallyImplyActions | 是否自动推断并添加 actions 控件（默认为 true）       |
| Widget?                  | flexibleSpace             | 灵活空间控件（通常用于实现可伸缩的背景）                 |
| PreferredSizeWidget?     | bottom                    | 底部固定控件（通常为 TabBar）                   |
| double?                  | elevation                 | 阴影高度（Z 轴）                            |
| double?                  | scrolledUnderElevation    | 当内容滚动到其下方时的阴影高度                      |
| Color?                   | shadowColor               | 阴影颜色                                 |
| Color?                   | surfaceTintColor          | 表面叠加色调（用于 Material 3 的高度染色效果）        |
| bool                     | forceElevated             | 是否强制显示阴影（即使没有内容滚动到其下方，默认为 false）     |
| Color?                   | backgroundColor           | 背景颜色                                 |
| Color?                   | foregroundColor           | 前景颜色（文本和图标的默认颜色）                     |
| IconThemeData?           | iconTheme                 | 图标主题样式                               |
| IconThemeData?           | actionsIconTheme          | 右侧操作按钮的图标主题样式                        |
| bool                     | primary                   | 是否应用屏幕顶部状态栏的内边距（默认为 true）            |
| bool                     | excludeHeaderSemantics    | 是否将标题排除在语义头部之外（默认为 false）            |
| double?                  | collapsedHeight           | 收起状态下应用栏的高度                          |
| double?                  | expandedHeight            | 展开状态下应用栏的高度                          |
| bool                     | stretch                   | 是否在过度滚动时拉伸展开（默认为 false）              |
| double                   | stretchTriggerOffset      | 触发拉伸回调的滚动偏移量（默认为 100.0）              |
| Future<void> Function()? | onStretchTrigger          | 触发拉伸时的异步回调函数                         |
| ShapeBorder?             | shape                     | 形状（边框及圆角等）                           |
| double                   | toolbarHeight             | 工具栏的高度（默认为 kToolbarHeight 即 56.0）    |
| double?                  | leadingWidth              | 左侧 leading 控件的宽度（默认为 56.0）           |
| TextStyle?               | toolbarTextStyle          | 工具栏的默认文本样式                           |
| TextStyle?               | titleTextStyle            | 标题的文本样式                              |
| SystemUiOverlayStyle?    | systemOverlayStyle        | 系统状态栏样式（亮度等）                         |
| bool                     | forceMaterialTransparency | 是否强制使用透明材质（默认为 false）                |
| bool                     | useDefaultSemanticsOrder  | 是否使用默认的语义顺序（默认为 true）                |
| Clip?                    | clipBehavior              | 内容溢出时的裁剪行为                           |
| EdgeInsetsGeometry?      | actionsPadding            | 右侧操作按钮的内边距                           |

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
## Sliver 布局协议

Sliver 的布局协议如下：

1. Viewport 将当前布局和配置信息通过 SliverConstraints 传递给 Sliver。
2. Sliver 确定自身的位置、绘制等信息，保存在 geometry 中（一个 SliverGeometry 类型的对象）。
3. **Viewport 读取 geometry 中的信息来对 Sliver 进行布局和绘制**。

SliverConstraints的定义：
```dart
class SliverConstraints extends Constraints {
    //主轴方向
    AxisDirection? axisDirection;
    //Sliver 沿着主轴从列表的哪个方向插入？枚举类型，正向或反向
    GrowthDirection? growthDirection;
    //用户滑动方向
    ScrollDirection? userScrollDirection;
    //当前Sliver理论上（可能会固定在顶部）已经滑出可视区域的总偏移
    double? scrollOffset;
    //当前Sliver之前的Sliver占据的总高度，因为列表是懒加载，如果不能预估时，该值为double.infinity
    double? precedingScrollExtent;
    //上一个 sliver 覆盖当前 sliver 的长度（重叠部分的长度），通常在 sliver 是 pinned/floating
    //或者处于列表头尾时有效，当可滚动组件支持弹性拉伸时，向上或向下的偏移量。
    double? overlap;
    //当前Sliver在Viewport中的最大可以绘制的区域。
    //绘制如果超过该区域会比较低效（因为不会显示）
    double? remainingPaintExtent;
    //纵轴的长度；如果列表滚动方向是垂直方向，则表示列表宽度。
    double? crossAxisExtent;
    //纵轴方向
    AxisDirection? crossAxisDirection;
    //Viewport在主轴方向的长度；如果列表滚动方向是垂直方向，则表示列表高度。
    double? viewportMainAxisExtent;
    //Viewport 预渲染区域的起点[-Viewport.cacheExtent, 0]
    double? cacheOrigin;
    //Viewport加载区域的长度，范围:
    //[viewportMainAxisExtent,viewportMainAxisExtent + Viewport.cacheExtent*2]
    double? remainingCacheExtent;
}
```

SliverGeometry的定义：
```dart
const SliverGeometry({
  //Sliver在主轴方向预估长度，大多数情况是固定值，用于计算sliverConstraints.scrollOffset
  this.scrollExtent = 0.0, 
  this.paintExtent = 0.0, // 可视区域中的绘制长度
  this.paintOrigin = 0.0, // 绘制的坐标原点，相对于自身布局位置
  //在 Viewport中占用的长度；如果列表滚动方向是垂直方向，则表示列表高度。
  //范围[0,paintExtent]
  double? layoutExtent, 
  this.maxPaintExtent = 0.0,//最大绘制长度
  this.maxScrollObstructionExtent = 0.0,
  double? hitTestExtent, // 点击测试的范围
  bool? visible,// 是否显示
  //是否会溢出Viewport，如果为true，Viewport便会裁剪
  this.hasVisualOverflow = false,
  //scrollExtent的修正值：layoutExtent变化后，为了防止sliver突然跳动（应用新的layoutExtent）
  //可以先进行修正，具体的作用在后面 SliverFlexibleHeader 示例中会介绍。
  this.scrollOffsetCorrection,
  double? cacheExtent, // 在预渲染区域中占据的长度
}) 
```

Sliver布局模型和盒布局模型的布局流程基本相同：父组件告诉子组件约束信息 > 子组件根据父组件的约束确定自生大小 > 父组件获得子组件大小调整其位置。不同是：

1. 父组件传递给子组件的约束信息不同。盒模型传递的是 BoxConstraints，而 Sliver 传递的是 SliverConstraints。
2. 描述子组件布局信息的对象不同。盒模型的布局信息通过 Size 和 offset描述 ，而 Sliver的是通过 SliverGeometry 描述。
3. 布局的起点不同。Sliver布局的起点一般是Viewport ，而盒模型布局的起点可以是任意的组件。
## 自定义Sliver标准流程
### 三层结构

```
StatelessWidget，对外暴露
  └── SingleChildRenderObjectWidget，桥接层
        └── RenderSliverSingleBoxAdapter，渲染核心
              └── LayoutBuilder（child，通过自定义约束拿到相关信息）
```

| 层            | 职责                                                             |
| ------------ | -------------------------------------------------------------- |
| **Widget 层** | 接收参数，构建 child                                                  |
| **桥接层**      | `createRenderObject` 创建 RenderObject，`updateRenderObject` 同步属性 |
| **渲染层**      | 实现 `performLayout`，计算 `SliverGeometry`                         |
### SingleChildRenderObjectWidget

Flutter渲染层的一个抽象基类(该类继承了RenderObjectWidget)，专门用于**只有一个子节点**的自定义渲染组件。
```dart
abstract class SingleChildRenderObjectWidget extends RenderObjectWidget {
  const SingleChildRenderObjectWidget({super.key, this.child});

  final Widget? child;

  @override
  SingleChildRenderObjectElement createElement() => SingleChildRenderObjectElement(this);

}
```
#### widget层级关系
```
Widget（抽象根）
├── StatelessWidget / StatefulWidget       ← 业务层，只描述 UI
├── ProxyWidget                            ← 代理类
│   └── InheritedWidget                    ← 数据共享
└── RenderObjectWidget                     ← 渲染层，直接操作 RenderObject
    ├── LeafRenderObjectWidget             ← 无子节点
    ├── SingleChildRenderObjectWidget      ← 一个子节点
    └── MultiChildRenderObjectWidget       ← 多个子节点
```
#### 两个抽象方法
-  `createRenderObject`：创建渲染对象
```dart
@override
RenderObject createRenderObject(BuildContext context) {
  // 返回的是一个渲染对象
  return MyRenderObject(property: this.property);
}
```
- `updateRenderObject`：更新渲染对象
```dart
@override
void updateRenderObject(BuildContext context, MyRenderObject renderObject) {
  // 渲染对象中的属性
  renderObject.property = this.property;   // 同步新属性
}
```
### RenderSliverSingleBoxAdapter

Flutter **渲染层**的一个抽象基类，专门用于**只有一个 Box 子节点的自定义 Sliver**。
**继承关系**：
```
RenderObject
└── RenderSliver
    └── RenderSliverSingleBoxAdapter          ← 抽象基类
```
**`RenderSliverSingleBoxAdapter`** 内部以及封装了`child` 属性、`setChildParentData`、`childMainAxisPosition` 等，**只需实现 `performLayout` 和 `paint`(有默认实现，可以不自定义实现)。**
#### performLayout

**实现基本思路：**
```
获取父级约束 -> 布局子节点 -> 计算自身尺寸/几何信息 -> 将信息返回给父级
```

**在performLayout中能够使用的一些变量(不管是在Sliver中还是RenderBox)：**
1. **约束信息：使用contraints变量获取**
	- BoxConstraints
	- SliverConstraints
2. 子节点的layout方法：进行子节点布局
**接受两个参数**：

| 类型          | 名称               | 含义                           |
| ----------- | ---------------- | ---------------------------- |
| Constraints | constraints      | 子节点的约束信息                     |
| bool?       | `parentUsesSize` | 是否允许父级组件读取子组件的布局信息(默认为false) |
3. `markNeedsLayout` 与 `relayoutBoundary` 
	- markNeedsLayout：一个函数，表示子节点需要重新进行布局，并会不断向上扩大布局范围直到遇到布局边界。
	- relayoutBoundary：确认重新布局的边界。一个 `RenderObject` 成为 `relayoutBoundary` 的条件（满足任一）：
		- `parentUsesSize == false`（父级不依赖它的尺寸）。
		- 父级约束是 tight 的（尺寸已确定）。
		- 父级是 `RenderView`（根）。
		- 显式调用 `markNeedsLayout` 时指定。
4. geometry属性：保存子组件自身的几何信息。
```dart
geometry = SliverGeometry(
	scrollExtent: layoutExtent,
	paintOrigin: -overScroll,
	paintExtent: paintExtent,
	maxPaintExtent: paintExtent,
	layoutExtent: layoutExtent,
);
```
5. `ParentData`：挂在子级 `RenderObject` 上的数据，由父级在布局时写入、在绘制/hit test 时读取。
**常见 `ParentData`：**

|类|所属|存的字段|
|---|---|---|
|`BoxParentData`|`RenderBox`|`offset`（子级相对父级的位置）|
|`FlexParentData`|`RenderFlex`|`flex`、`fit`|
|`StackParentData`|`RenderStack`|`top`、`left`、`right`、`bottom`、`width`、`height`|
|`SliverPhysicalParentData`|Sliver|`paintOffset`|
|`SliverLogicalParentData`|Sliver|`layoutOffset`|
```dart
@override
void performLayout() {
  for (final child in getChildren()) {
    child.layout(constraints);
    final childParentData = child.parentData as BoxParentData;
    childParentData.offset = Offset(x, y);   // 告诉子级画在哪
  }
}
```
