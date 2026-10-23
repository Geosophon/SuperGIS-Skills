# 显示您的位置

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/display-your-location/`

## 片段 1

```javascript
<script>
        require([
            "geoscene/config",
            "geoscene/Map",
            "geoscene/views/MapView",
            "geoscene/widgets/Locate",
        ], function(
            geosceneConfig,
            Map,
            MapView,
            Locate,
        ) {
```


## 片段 2

```javascript
const locate = new Locate({
    view: view,
    useHeadingEnabled: false,
    goToOverride: function(view, options) {
        options.target.scale = 1500;
        return view.goTo(options.target);
    }
});
view.ui.add(locate, "top-left");
```


## 片段 3

```javascript
<script>
        require([
            "geoscene/config",
            "geoscene/Map",
            "geoscene/views/MapView",
            "geoscene/widgets/Locate",

            "geoscene/widgets/Track",
            "geoscene/Graphic"

        ], function(
            geosceneConfig,
            Map,
            MapView,
            Locate,

            Track,
            Graphic
        ) {
```


## 片段 4

```javascript
const track = new Track({
        view: view,
        graphic: new Graphic({
            symbol: {
                type: "simple-marker",
                size: "12px",
                color: "green",
                outline: {
                    color: "#efefef",
                    width: "1.5px"
                }
            }
        }),
        useHeadingEnabled: false
    });
    view.ui.add(track, "top-left");
```

