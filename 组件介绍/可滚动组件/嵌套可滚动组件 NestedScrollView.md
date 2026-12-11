解决子组件中含有相同滚动方向的滚动组件，导致父级组件在滚动时无法正常工作的问题。

NestedScrollView 在逻辑上将可滚动组件分为了 **header 和 body 两部分**，header 部分我们可以认为是**外部**可滚动组件（outer scroll view），可以认为这个可滚动组件就是 CustomScrollView ，所以它只能接收 Sliver，我们通过`headerSliverBuilder` 来构建一个 Sliver 列表给外部的可滚动组件；而 body 部分可以接收任意的可滚动组件，该可滚动组件称为**内部**可滚动组件 （inner scroll view）。
# NestedScrollView 原理
NestedScrollView结构图：
![NestedScrollView结构图](../../images/6-33.ec44c54a.png)
有几点解释：
1. NestedScrollView 整体就是一个 CustomScrollView （实际上是 CustomScrollView 的一个子类）
2. header 和 body 都是 CustomScrollView 的子 Sliver ，注意，虽然 body 是一个 RenderBox，但是它会被包装为 Sliver 。
3. CustomScrollView 将其所有子 Sliver 在逻辑上分为 header 和 body 两部分：header 是前面部分、body 是后面部分。
4. 当 body 是一个可滚动组件时， 它和 CustomScrollView 分别有一个 Scrollable ，由于 body 在 CustomScrollView 的内部，所以称其为内部可滚动组件，称 CustomScrollView 为外部可滚动组件；同时 因为 header 部分是 Sliver，所以没有独立的 Scrollable，滑动时是受 CustomScrollView 的 Scrollable 控制，所以为了区分，可以称 header 为外部可滚动组件（Flutter 文档中是这么约定的）。
5. NestedScrollView 核心功能就是通过一个协调器来协调外部（outer）可滚动组件和内部（inner）可滚动组件的滚动，以使滑动效果连贯统一，协调器的实现原理就是分别给内外可滚动组件分别设置一个 controller，然后通过这两个controller 来协调控制它们的滚动，需注意内部可滚动组件不能设置controller和 `primary`，这是因为 NestedScrollView 的协调器中已经指定了它的 controller，如果重新设定则协调器将会失效。。
# 相关参数
| 类型                                          | 必选参数                | 含义                                       |
| ------------------------------------------- | ------------------- | ---------------------------------------- |
| List`<Widget>` Function(BuildContext, bool) | headerSliverBuilder | 用于构建头部 Sliver 控件列表的回调函数（参数为上下文和内部是否正在滚动） |
| Widget                                      | body                | 可滚动的主体内容控件                               |

| 类型                | 可选参数               | 含义                                  |
| ----------------- | ------------------ | ----------------------------------- |
| Key?              | key                | 控件的唯一标识符                            |
| bool              | floatHeaderSlivers | 头部 Sliver 是否在向下滑动时立即浮动显示（默认为 false） |
| ScrollController? | controller         | 控制滚动行为并监听滚动位置的控制器                   |
| Axis              | scrollDirection    | 滚动的方向（默认为 vertical 垂直滚动）            |
| bool              | reverse            | 是否反转滚动方向（默认为 false）                 |
| ScrollPhysics?    | physics            | 滚动的物理特性（如弹性边界、固定边界等）                |
| DragStartBehavior | dragStartBehavior  | 拖拽手势开始的行为方式（默认为 start）              |
| Clip              | clipBehavior       | 子控件内容溢出时的裁剪行为（默认为 hardEdge）         |
| HitTestBehavior   | hitTestBehavior    | 命中测试的行为方式（默认为 opaque）               |
| String?           | restorationId      | 用于状态恢复的唯一标识符                        |
| ScrollBehavior?   | scrollBehavior     | 描述滚动行为的配置（覆盖默认的平台滚动行为）              |
