AnimatedList 和 ListView 的功能大体相似，不同的是， **AnimatedList 可以在列表中插入或删除节点时执行一个动画**，在需要添加或删除列表项的场景中会提高用户体验。
# 添加和删除元素的方法
在对列表源数据进行删除或添加时，同时调用以下对于方法，才可实现动画效果(效果可根据duration属性来实现)。
```dart
void insertItem(int index, { Duration duration = _kDuration });

void removeItem(int index, AnimatedListRemovedItemBuilder builder, { Duration duration = _kDuration }) ;
```
# 相关属性
| 类型                                                      | 必选参数        | 含义                                           |
| ------------------------------------------------------- | ----------- | -------------------------------------------- |
| Widget Function(BuildContext, int, Animation`<double>`) | itemBuilder | 根据构建上下文、索引和动画动态构建子控件的回调函数，Animation为动画值(0-1) |

| 类型                  | 可选参数              | 含义                           |
| ------------------- | ----------------- | ---------------------------- |
| Key?                | key               | 控件的唯一标识符                     |
| int                 | initialItemCount  | 初始显示的子控件数量（默认为 0）            |
| Axis                | scrollDirection   | 滚动的方向（默认为 vertical 垂直滚动）     |
| bool                | reverse           | 是否反转滚动方向（默认为 false）          |
| ScrollController?   | controller        | 控制滚动行为并监听滚动位置的控制器            |
| bool?               | primary           | 是否与此控件的主滚动控制器关联（默认根据条件推断）    |
| ScrollPhysics?      | physics           | 滚动的物理特性（如弹性边界、固定边界等）         |
| bool                | shrinkWrap        | 是否根据子控件的总大小确定自身尺寸（默认为 false） |
| EdgeInsetsGeometry? | padding           | 列表内部的内边距                     |
| Clip                | clipBehavior      | 子控件内容溢出时的裁剪行为（默认为 hardEdge）  |
| ScrollCacheExtent?  | scrollCacheExtent | 滚动缓存区域的具体配置                  |
