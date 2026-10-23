# 地图 (2D) 简介

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/maps-2d/`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1, maximum-scale=1, user-scalable=no" />
    <title>GeoScene</title>
    <style>
        html, body, #viewDiv { padding: 0; margin: 0; height: 100%; width: 100%; }
    </style>
    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/"></script>
</head>
<body>
    <div id="viewDiv"></div>
    <script>
require(["geoscene/Map", "geoscene/views/MapView"], function(Map, MapView) {
const myMap = new Map({ //创建一个地图对象
    basemap: "tianditu-vector",
    layers: additionalLayers // 添加图层集合，可选
});

const mapView = new MapView({ // 地图对象对应的视图
    map: myMap,
    container: "mapDiv"
});
});
    </script>
</body>
</html>
```


## 片段 1

```javascript
const myMap = new Map({ //创建一个地图对象
    basemap: "tianditu-vector",
    layers: additionalLayers // 添加图层集合，可选
});

const mapView = new MapView({ // 地图对象对应的视图
    map: myMap,
    container: "mapDiv"
});
```


## 片段 2

```javascript
const webMap = new WebMap({ // 引用webmap定义地图对象
    portalItem: {
        id: "2a78a76e9a4144f9873355367ae76e26",
        portal: "https://www.geosceneonline.cn/geoscene" // 默认值，GeoScene Online门户
    }
});

const view = new MapView({
    map: webMap,
    container: "viewDiv"
});
```


## 片段 3

```javascript
const mapView = new MapView({
    map: myMap,
    container: "mapViewDiv"
});
```


## 片段 4

```javascript
const view = new MapView({
    center: [ 112, 38 ],          // 地图中心点的经纬度
    zoom: 13                      // 设置地图显示级别为13
});
```


## 片段 5

```javascript
view.goTo( // 平移到一个点，动画持续时间为5秒
 { center: [114, 39] },
 { duration: 5000 }
);
```


## 片段 6

```javascript
view.popupEnabled = false; // 取消默认的窗口弹出

view.on("click", function(event) { // 添加鼠标单击事件
    view.hitTest(event).then(function (hitTestResults){ // 查询点击处的要素
        if(hitTestResults.results) {
            view.openPopup({ // 打开弹窗，显示结果
            location: event.mapPoint,
            title: "测试选中结果",
            content: "选中" + hitTestResults.results.length
            });
        }
    })
});
```


## 片段 7

```javascript
var searchWidget = new Search({
    view: view
 });

  // 将查找微件添加到视图右上角
 view.ui.add(searchWidget, {
    position: "top-right"
 });
```

