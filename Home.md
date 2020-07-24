欢迎使用百度地图Flutter插件！

### 插件除了由Fluttify生成的原生接口绑定外，主要分为6个文件
- `bmap_view.widget.dart`: `BmapView`是主要的负责显示地图的widget。
- `bmap_controller.dart`: `BmapController`会在地图创建完成的回调中传给dart端，此时可以通过调用`BmapController`来控制地图。
- `bmap_service.dart`: 存放所有与地图无直接联系的功能，比如说转换坐标。
- `map_delegates.dart`: 存放回调类。
- `models.dart`: 存放模型类。