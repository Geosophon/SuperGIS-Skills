# 场景 (3D) 简介

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/scenes-3d/`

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
const myMap = new Map({ // Create a Map object
    basemap: "tianditu-vector",
    layers: additionalLayers // Optionally, add additional layers collection
});

const sceneView = new SceneView({ // The View for the Map object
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
const myMap = new Map({ // Create a Map object
    basemap: "tianditu-vector",
    layers: additionalLayers // Optionally, add additional layers collection
});

const sceneView = new SceneView({ // The View for the Map object
    map: myMap,
    container: "mapDiv"
});
```


## 片段 2

```javascript
const webScene = new WebScene({ // Define the web scene reference
    portalItem: {
        id: "17665b4c5cc743a9b991edfbb2d02a74",
        portal: "https://www.geosceneonline.cn/geoscene" // 默认值，GeoScene Online门户
    }
});

const view = new SceneView({ // Load the web scene
    map: webScene,
    container: "viewDiv"
});
```


## 片段 3

```javascript
const sceneView = new SceneView({ // Create SceneView object
    map: myMap,
    container: "sceneViewDiv"
});
```


## 片段 4

```javascript
var view = new SceneView({
    camera: {
        position: [
            -122, // 经度
            38, // 纬度
            50000 // 高程，单位米
        ],
        heading: 95, // 相机观察方向
        tilt: 65 // 相机相对于地面的倾斜
    }
});
```


## 片段 5

```javascript
const view = new SceneView({
    center: [ 112, 38 ], // The center of the map as lon/lat
    zoom: 13 // Sets the zoom level of detail (LOD) to 13
});
```


## 片段 6

```javascript
view.goTo( // go to point with a custom animation duration
    { center: [114, 39] },
    { duration: 5000 }
);
```


## 片段 7

```javascript
view.popupEnabled = false; //取消默认的窗口弹出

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


## 片段 8

```javascript
var searchWidget = new Search({
    view: view
 });

 view.ui.add(searchWidget, {
    position: "top-right"
 });
```

