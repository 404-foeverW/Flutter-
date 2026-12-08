TabBarView 是 Material 组件库中提供了 Tab 布局组件，通常和 TabBar 配合使用。
# TabBarView
TabBarView 是一个封装了 PageView的组件。
## 相关参数
|类型|必选参数|含义|
|---|---|---|
|List<Widget>|children|排列在 TabBarView 中的页面/控件列表|

| 类型                | 可选参数              | 含义                                                                                   |
| ----------------- | ----------------- | ------------------------------------------------------------------------------------ |
| Key?              | key               | 控件的唯一标识符                                                                             |
| TabController?    | controller        | 控制 Tab 切换和同步状态的控制器，通常和 TabBar 联动。如果没有指定，则会在组件树中向上查找并使用最近的一个 `DefaultTabController` 。 |
| ScrollPhysics?    | physics           | 滚动的物理特性（如弹性边界、固定边界等）                                                                 |
| DragStartBehavior | dragStartBehavior | 拖拽手势开始的行为方式（默认为 start）                                                               |
| double            | viewportFraction  | 每个页面占据视口宽度的比例（默认为 1.0）                                                               |
| Clip              | clipBehavior      | 子控件内容溢出时的裁剪行为（默认为 hardEdge）                                                          |
# TabBar
TabBar 为 TabBarView 的导航标题。
## 相关参数

| 类型             | 必选参数 | 含义                   |
| -------------- | ---- | -------------------- |
| List`<Widget>` | tabs | 显示在 Tab 栏中的 Tab 控件列表 |

| 类型                            | 可选参数                              | 含义                             |
| ----------------------------- | --------------------------------- | ------------------------------ |
| Key?                          | key                               | 控件的唯一标识符                       |
| TabController?                | controller                        | 控制 Tab 切换和同步状态的控制器             |
| TabBarScrollController?       | scrollController                  | 控制 Tab 栏滚动行为的控制器               |
| bool                          | isScrollable                      | Tab 栏是否可滚动（默认为 false）          |
| EdgeInsetsGeometry?           | padding                           | Tab 栏的内边距                      |
| Color?                        | indicatorColor                    | 底部指示器的颜色                       |
| bool                          | automaticIndicatorColorAdjustment | 是否自动调整指示器颜色（默认为 true）          |
| double                        | indicatorWeight                   | 底部指示器的线条粗细（默认为 2.0）            |
| EdgeInsetsGeometry            | indicatorPadding                  | 底部指示器的内边距（默认为 EdgeInsets.zero） |
| Decoration?                   | indicator                         | 自定义底部指示器的外观装饰                  |
| TabBarIndicatorSize?          | indicatorSize                     | 指示器的宽度尺寸模式（跟随 Tab 或撑满）         |
| Color?                        | dividerColor                      | Tab 栏底部分隔线的颜色                  |
| double?                       | dividerHeight                     | Tab 栏底部分隔线的高度                  |
| Color?                        | labelColor                        | 选中 Tab 的文本颜色                   |
| TextStyle?                    | labelStyle                        | 选中 Tab 的文本样式                   |
| EdgeInsetsGeometry?           | labelPadding                      | 每个 Tab 的内边距                    |
| Color?                        | unselectedLabelColor              | 未选中 Tab 的文本颜色                  |
| TextStyle?                    | unselectedLabelStyle              | 未选中 Tab 的文本样式                  |
| DragStartBehavior             | dragStartBehavior                 | 拖拽手势开始的行为方式（默认为 start）         |
| WidgetStateProperty<Color?>?  | overlayColor                      | 根据不同交互状态响应的水波纹/覆盖层颜色           |
| MouseCursor?                  | mouseCursor                       | 鼠标悬停在 Tab 上时显示的指针样式            |
| bool?                         | enableFeedback                    | 是否启用触觉反馈                       |
| void Function(int)?           | onTap                             | 点击 Tab 时的回调函数（参数为被点击 Tab 的索引）  |
| void Function(bool, int)?     | onHover                           | 鼠标悬停在 Tab 上时的回调（参数为是否悬停及索引）    |
| void Function(bool, int)?     | onFocusChange                     | 焦点改变时的回调（参数为是否获取焦点及索引）         |
| ScrollPhysics?                | physics                           | 可滚动 Tab 栏的滚动物理特性               |
| InteractiveInkFeatureFactory? | splashFactory                     | 自定义水波纹效果的工厂                    |
| BorderRadius?                 | splashBorderRadius                | 水波纹效果的圆角半径                     |
| TabAlignment?                 | tabAlignment                      | Tab 在栏中的对齐方式（Material 3 适用）    |
| TextScaler?                   | textScaler                        | 文本的缩放器                         |
| TabIndicatorAnimation?        | indicatorAnimation                | 指示器的动画效果配置                     |
# Tab
用于给TabBar做导航标题的组件。
## 相关属性
|类型|可选参数|含义|
|---|---|---|
|Key?|key|控件的唯一标识符|
|String?|text|Tab 上显示的文本内容|
|Widget?|icon|Tab 上显示的图标控件|
|EdgeInsetsGeometry?|iconMargin|图标与文本之间的间距|
|double?|height|Tab 的高度|
|Widget?|child|自定义的 Tab 子控件（如果提供，将覆盖 text 和 icon）|
