# npm 入门

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/get-started-npm/`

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
    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/@geoscene/core/assets/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/@geoscene/core/Map.js"></script>
</head>
<body>
    <div id="viewDiv"></div>
    <script>
require(["geoscene/Map", "geoscene/views/MapView"], function(Map, MapView) {
import "./index.css";
import Map from "@geoscene/core/Map";
import MapView from "@geoscene/core/views/MapView";

const map = new Map({
    basemap: "topo-vector"
});

const view = new MapView({
    container: "viewDiv", // reference the div id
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
#viewDiv {
    padding: 0;
    margin: 0;
    height: 100%;
    width: 100%;
}
```


## 片段 2

```javascript
import "./index.css";
import Map from "@geoscene/core/Map";
import MapView from "@geoscene/core/views/MapView";

const map = new Map({
    basemap: "topo-vector"
});

const view = new MapView({
    container: "viewDiv", // reference the div id
    map: map,
    zoom: 4,
    center: [15, 65]
});
```


## 片段 3

```javascript
@import "https://js.geoscne.cn/4.32/@geoscene/core/assets/geoscene/themes/dark/main.css";
```


## 片段 4

```javascript
@import "@geoscene/core/assets/geoscene/themes/dark/main.css";
```


## 片段 5

```javascript
{
    "scripts": {
        "dev": "npm run copy:all && vite",
        "build": "npm run copy:all && vite build",
        "copy:all": "npm run copy:components && npm run copy:core",
        "copy:core": "cpx ./node_modules/@geoscene/core/assets/\*\*/\*.\* /path-to-your-assets/",
        "postinstall": "npm run copy:all"
    }
}
```


## 片段 6

```javascript
// Configure the asset path to your desired directory for components and core
    import geosceneConfig from "@geoscene/core/config.js";
    import { setAssetPath as setMapAssetPath } from "@geoscene/core/assets";

    // @geoscene/core assets
    geosceneConfig.assetsPath = "/path-to-your-assets/";

    // map-components assets
    setMapAssetPath("/path-to-your-assets/");
```


## 片段 7

```javascript
// Default import
    import WebMap from "@geoscene/core/WebMap.js";

    // Namespace import
    import \* as projection from "@geoscene/core/geometry/projection.js";
```


## 片段 8

```javascript
// Named import
    import { load, project } from "@geoscene/core/geometry/projection.js";
```


## 片段 9

```javascript
// Named import using an alias
    import { load as projectionLoad, project } from "@geoscene/core/geometry/projection.js";
```


## 片段 10

```javascript
<link rel="stylesheet" href="https://js.geoscene.cn/4.32/@geoscene/core/assets/geoscene/themes/light/main.css">

    <script type="module">
    import Map from 'https://js.geoscene.cn/4.32/@geoscene/core/Map.js';
    const map = new Map({
        basemap: "tianditu-vector"
    });
    </script>
```

