# 显示 Web 场景

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/display-a-web-scene/`

## 片段 1

```javascript
"geoscene/config",

    "geoscene/Map",
    "geoscene/MapView",

    "geoscene/WebScene",
    "geoscene/views/SceneView",
    "geoscene/widgets/Legend"

    ], function(geosceneConfig, WebScene, SceneView, Legend) {
```


## 片段 2

```javascript
const map = new Map ({
    basemap: "tianditu-vector"
});

const view = new MapView({
    map: map,
    center: [-118.805, 34.027], // Longitude, latitude
    zoom: 13, // Zoom level
    container: "viewDiv" // Div element
});
```


## 片段 3

```javascript
const webscene = new WebScene({
    portalItem: {
        id: "17665b4c5cc743a9b991edfbb2d02a74"
    }
});
```


## 片段 4

```javascript
const webscene = new WebScene({
    portalItem: {
        id: "17665b4c5cc743a9b991edfbb2d02a74"
    }
});

const view = new SceneView({
    container: "viewDiv",
    map: webscene
});
```


## 片段 5

```javascript
const view = new SceneView({
    container: "viewDiv",
    map: webscene
});

const legend = new Legend ({
    view:view
});

view.ui.add(legend, "top-right");
```

