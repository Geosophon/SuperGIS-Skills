# 显示场景

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/display-a-scene/`

## 页面

```html
<html>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="initial-scale=1, maximum-scale=1, user-scalable=no">
        <title>GeoScene Maps SDK for JavaScript Tutorials: Display a scene</title>
        <style>
        html, body, \#viewDiv {
            padding: 0;
            margin: 0;
            height: 100%;
            width: 100%;
        }
        </style>
        <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/"></script>
</head>
    <body>
        <div id="viewDiv"></div>
        <script>
require([
                "geoscene/config",
                "geoscene/Map",
                "geoscene/views/SceneView"
                ], function(geosceneConfig, Map, SceneView) {
const map = new Map({
                basemap: "tianditu-image", //Basemap layer service
                ground: "world-elevation", //Elevation service
            });

            const view = new SceneView({
            container: "viewDiv",
            map: map,
                camera: {
                    position: {
                        x: 128.0522605138008, //Longitude
                        y: 41.847540077153155, //Latitude
                        z: 9260 //Meters
                    },
                    tilt: 65
                }
            });
});
    </script>
</body>
</html>
```


## 片段 1

```html
<html>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="initial-scale=1, maximum-scale=1, user-scalable=no">
        <title>GeoScene Maps SDK for JavaScript Tutorials: Display a scene</title>
        <style>
        html, body, \#viewDiv {
            padding: 0;
            margin: 0;
            height: 100%;
            width: 100%;
        }
        </style>
    </head>
    <body>
        <div id="viewDiv"></div>
    </body>
</html>
```


## 片段 2

```html
<html>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="initial-scale=1, maximum-scale=1, user-scalable=no">
        <title>GeoScene Maps SDK for JavaScript Tutorials: Display a scene</title>
        <style>
            html, body, \#viewDiv {
                padding: 0;
                margin: 0;
                height: 100%;
                width: 100%;
            }
        </style>

        <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
        <script src="https://js.geoscene.cn/4.32/"></script>

    </head>
    <body>
        <div id="viewDiv"></div>
    </body>
</html>
```


## 片段 3

```html
<html>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="initial-scale=1, maximum-scale=1, user-scalable=no">
        <title>GeoScene Maps SDK for JavaScript Tutorials: Display a scene</title>
        <style>
            html, body, \#viewDiv {
                padding: 0;
                margin: 0;
                height: 100%;
                width: 100%;
            }
        </style>

        <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
        <script src="https://js.geoscene.cn/4.32/"></script>

        <script>
            require([
                "geoscene/config",
                "geoscene/Map",
                "geoscene/views/SceneView"
                ], function(geosceneConfig, Map, SceneView) {

            });
        </script>

    </head>
    <body>
        <div id="viewDiv"></div>
    </body>
</html>
```


## 片段 4

```javascript
const map = new Map({
                basemap: "tianditu-image", //Basemap layer service
                ground: "world-elevation", //Elevation service
            });
```


## 片段 5

```javascript
const map = new Map({
                basemap: "tianditu-image", //Basemap layer service
                ground: "world-elevation", //Elevation service
            });

            const view = new SceneView({
            container: "viewDiv",
            map: map,
                camera: {
                    position: {
                        x: 128.0522605138008, //Longitude
                        y: 41.847540077153155, //Latitude
                        z: 9260 //Meters
                    },
                    tilt: 65
                }
            });
```

