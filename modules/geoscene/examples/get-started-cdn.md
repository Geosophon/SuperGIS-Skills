# CDN 入门

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/get-started-cdn/`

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
require([ "geoscene/Map", "geoscene/views/MapView" ], (Map, MapView) => {

    const map = new Map({
        basemap: "topo-vector"
    });

    const view = new MapView({
        container: "viewDiv", // reference to the div id
        map: map,
        zoom: 4,
        center: [15, 65]
    });

});
    </script>
</body>
</html>
```


## 片段 1

```javascript
<link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
<script src="https://js.geoscene.cn/4.32/"></script>
```


## 片段 2

```javascript
require([ "geoscene/Map", "geoscene/views/MapView" ], (Map, MapView) => {

    const map = new Map({
        basemap: "topo-vector"
    });

    const view = new MapView({
        container: "viewDiv", // reference to the div id
        map: map,
        zoom: 4,
        center: [15, 65]
    });

});
```

