# 编辑要素数据

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/edit-feature-data/`

## 片段 1

```javascript
const map = new Map({
        basemap: "tianditu-vector" // Basemap layer service
    });
```


## 片段 2

```javascript
require([
"geoscene/config",
"geoscene/Map",
"geoscene/views/MapView",

"geoscene/layers/FeatureLayer",
"geoscene/widgets/Editor"

], function(geosceneConfig, Map, MapView, FeatureLayer, Editor) {
```


## 片段 3

```javascript
// Reference a feature layer to edit
const myPointsFeatureLayer = new FeatureLayer({
    url: "https://www.geosceneonline.cn/server/rest/services/Hosted/My_Point/FeatureServer"
});

const map = new Map({
    basemap: "tianditu-vector", // Basemap layer service

    layers: [myPointsFeatureLayer]

});
```


## 片段 4

```javascript
const view = new MapView({
    container: "viewDiv",
    map: map,
    center: [116.3,39.9],
    zoom: 9
});

// Editor widget
const editor = new Editor({
    view: view
});
// Add widget to the view
view.ui.add(editor, "top-right");
```

