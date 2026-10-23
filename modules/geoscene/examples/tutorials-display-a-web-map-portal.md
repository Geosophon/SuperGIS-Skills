# 显示 Web 地图

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/display-a-web-map-portal/`

## 片段 1

```javascript
<script>
require([
    "geoscene/config",
    "geoscene/Map",
    "geoscene/WebMap",
    "geoscene/views/MapView",
    "geoscene/widgets/ScaleBar",
    "geoscene/widgets/Legend"
], function(geosceneConfig, WebMap, MapView, ScaleBar, Legend) {
```


## 片段 2

```javascript
const webmap = new WebMap({
    portalItem: {
        id: "2a78a76e9a4144f9873355367ae76e26"
    }
});
```


## 片段 3

```javascript
const webmap = new WebMap({
    portalItem: {
        id: "2a78a76e9a4144f9873355367ae76e26"
    }
});

const view = new MapView({
    container: "viewDiv",

    map: map,
    center: [-118.80500,34.02700],
    zoom: 13,

    map: webmap
});
```


## 片段 4

```javascript
const view = new MapView({
    container: "viewDiv",
    map: webmap
});

const scalebar = new ScaleBar({
    view: view
});

view.ui.add(scalebar, "bottom-left");
```


## 片段 5

```javascript
const scalebar = new ScaleBar({
    view: view
});

view.ui.add(scalebar, "bottom-left");

const legend = new Legend ({
    view: view
});
view.ui.add(legend, "top-right");
```

