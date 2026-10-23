# 查找长度和面积

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/find-length-and-area/`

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
<link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/">
    
        require([
            "geoscene/config",
            "geoscene/Map",
            "geoscene/views/MapView",

            "geoscene/widgets/ScaleBar",
            "geoscene/widgets/Sketch",
            "geoscene/Graphic",
            "geoscene/layers/GraphicsLayer",
            "geoscene/geometry/geometryEngine",

        ], (
            geosceneConfig,
            Map,
            MapView,

            ScaleBar,
            Sketch,
            Graphic,
            GraphicsLayer,
            geometryEngine,

        ) => {

            const map = new Map({
                basemap: "tianditu-vector", // Basemap layer service
            });

            const view = new MapView({
                container: "viewDiv",
                map: map,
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

        #measurements {
            padding: 4px 8px;
            font-size: 16px;
            bottom: 15px;
            left: 50%;
            margin-right: -50%;
            transform: translate(-50%,-50%);
        }

    </style>

    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/"></script>
    <script>
        require([
            "geoscene/config",
            "geoscene/Map",
            "geoscene/views/MapView"
            ], (
                geosceneConfig,
                Map,
                MapView,
            ) => {

                const map = new Map({
                    basemap: "tianditu-vector", // Basemap layer service
                });

                const view = new MapView({
                    container: "viewDiv",
                    map: map,

                });
    </script>
</head>
<body>
    <div id="viewDiv">

    <div id="measurements" class="geoscene-widget">
```


## 片段 2

```javascript
<link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/"></script>
    <script>
        require([
            "geoscene/config",
            "geoscene/Map",
            "geoscene/views/MapView",

            "geoscene/widgets/ScaleBar",
            "geoscene/widgets/Sketch",
            "geoscene/Graphic",
            "geoscene/layers/GraphicsLayer",
            "geoscene/geometry/geometryEngine",

        ], (
            geosceneConfig,
            Map,
            MapView,

            ScaleBar,
            Sketch,
            Graphic,
            GraphicsLayer,
            geometryEngine,

        ) => {

            const map = new Map({
                basemap: "tianditu-vector", // Basemap layer service
            });

            const view = new MapView({
                container: "viewDiv",
                map: map,
```


## 片段 3

```javascript
const view = new MapView({
        container: "viewDiv",
        map: map,

        center: [-10, 30],
        zoom: 3,

    });
```


## 片段 4

```javascript
center: [-10, 30],
        zoom: 3,

    });

    const scalebar = new ScaleBar({
        view: view,
        unit: "metric"
    });
```


## 片段 5

```javascript
center: [-10, 30],
        zoom: 3,

    });

    const scalebar = new ScaleBar({
        view: view,
        unit: "metric"
    });

    view.ui.add(scalebar, "bottom-right");
```


## 片段 6

```javascript
const scalebar = new ScaleBar({
        view: view,
        unit: "metric"
    });

    view.ui.add(scalebar, "bottom-right");

    const graphicsLayer = new GraphicsLayer();
    map.add(graphicsLayer);
```


## 片段 7

```javascript
const scalebar = new ScaleBar({
        view: view,
        unit: "metric"
    });

    view.ui.add(scalebar, "bottom-right");

    const graphicsLayer = new GraphicsLayer();
    map.add(graphicsLayer);

    const sketch = new Sketch({
        layer: graphicsLayer,
        view: view,
        availableCreateTools: ["polyline", "polygon", "rectangle"],
        creationMode: "update",
        updateOnGraphicClick: true,
        visibleElements: {
            createTools: {
                point: false,
                circle: false
            },
            selectionTools:{
                "lasso-selection": false,
                "rectangle-selection":false,
            },
            settingsMenu: false,
            undoRedoMenu: false
        }
    });
```


## 片段 8

```javascript
const sketch = new Sketch({
        layer: graphicsLayer,
        view: view,
        availableCreateTools: ["polyline", "polygon", "rectangle"],
        creationMode: "update",
        updateOnGraphicClick: true,
        visibleElements: {
            createTools: {
                point: false,
                circle: false
            },
            selectionTools:{
                "lasso-selection": false,
                "rectangle-selection":false,
            },
            settingsMenu: false,
            undoRedoMenu: false
        }
    });

    view.ui.add(sketch, "top-right");
```


## 片段 9

```javascript
view.ui.add(sketch, "top-right");

    const measurements = document.getElementById("measurements");
    view.ui.add(measurements, "manual");
```


## 片段 10

```javascript
const measurements = document.getElementById("measurements");
    view.ui.add(measurements, "manual");

    function getArea(polygon) {
    const geodesicArea = geometryEngine.geodesicArea(polygon, "square-kilometers");
    const planarArea = geometryEngine.planarArea(polygon, "square-kilometers");

}
```


## 片段 11

```javascript
function getArea(polygon) {
        const geodesicArea = geometryEngine.geodesicArea(polygon, "square-kilometers");
        const planarArea = geometryEngine.planarArea(polygon, "square-kilometers");

        measurements.innerHTML =
        "<b>Geodesic area</b>: " + geodesicArea.toFixed(2) + " km\xB2" + "| <b>Planar area</b>: " + planarArea.toFixed(2) + " km\xB2";

    }
```


## 片段 12

```javascript
measurements.innerHTML =
        "<b>Geodesic area</b>: " + geodesicArea.toFixed(2) + " km\xB2" + "| <b>Planar area</b>: " + planarArea.toFixed(2) + " km\xB2";

    }

    function getLength(line) {
        const geodesicLength = geometryEngine.geodesicLength(line, "kilometers");
        const planarLength = geometryEngine.planarLength(line, "kilometers");

    }
```


## 片段 13

```javascript
function getLength(line) {
        const geodesicLength = geometryEngine.geodesicLength(line, "kilometers");
        const planarLength = geometryEngine.planarLength(line, "kilometers");

        measurements.innerHTML =
        "<b>Geodesic length</b>: " + geodesicLength.toFixed(2) + " km" + "| <b>Planar length</b>: " + planarLength.toFixed(2) + " km";

    }
```


## 片段 14

```javascript
function getLength(line) {
        const geodesicLength = geometryEngine.geodesicLength(line, "kilometers");
        const planarLength = geometryEngine.planarLength(line, "kilometers");

        measurements.innerHTML =
        "<b>Geodesic length</b>: " + geodesicLength.toFixed(2) + " km" + "| <b>Planar length</b>: " + planarLength.toFixed(2) + " km";

    }

    function switchType(geom) {
        switch (geom.type) {
            case "polygon":
                getArea(geom);
                break;
            case "polyline":
                getLength(geom);
                break;
            default:
                console.log("No value found");
        }
    }
```


## 片段 15

```javascript
const measurements = document.getElementById("measurements");
    view.ui.add(measurements, "manual");

    const polygon = {
        type: "polygon",
        spatialReference: {
            wkid: 3857,
        },
        rings: [
            [
                [-4508069.082189632, 3599936.936171892],
                [-4508069.082189632, 5478453.343307884],
                [-2629552.6750536393, 5478453.343307884],
                [-2629552.6750536393, 3599936.936171892],
                [-4508069.082189632, 3599936.936171892],
            ],
        ],
    };

    const simplePolygonSymbol = {
        type: "simple-fill",
        outline: {
            color: [200, 0, 0],
            width: 2,
        },
    };
```


## 片段 16

```javascript
const measurements = document.getElementById("measurements");
    view.ui.add(measurements, "manual");

    const polygon = {
        type: "polygon",
        spatialReference: {
         wkid: 3857,
        },
        rings: [
            [
                [-4508069.082189632, 3599936.936171892],
                [-4508069.082189632, 5478453.343307884],
                [-2629552.6750536393, 5478453.343307884],
                [-2629552.6750536393, 3599936.936171892],
                [-4508069.082189632, 3599936.936171892],
            ],
        ],
    };

    const simplePolygonSymbol = {
        type: "simple-fill",
        outline: {
            color: [200, 0, 0],
            width: 2,
        },
    };

    const polygonGraphic = new Graphic({
        geometry: polygon,
        symbol: simplePolygonSymbol
    });

    graphicsLayer.add(polygonGraphic);
```


## 片段 17

```javascript
graphicsLayer.add(polygonGraphic);

    view.when(() => {
        sketch.update(polygonGraphic);
        getArea(polygonGraphic.geometry);
    });
```


## 片段 18

```javascript
view.when(() => {
        sketch.update(polygonGraphic);
        getArea(polygonGraphic.geometry);
    });

    sketch.on("update", (e) => {
        const geometry = e.graphics[0].geometry;

    });
```


## 片段 19

```javascript
sketch.on("update", (e) => {
        const geometry = e.graphics[0].geometry;

        if (e.state === "start") {
            switchType(geometry);
        }

        if (e.state === "complete") {
            graphicsLayer.remove(graphicsLayer.graphics.getItemAt(0));
            measurements.innerHTML = null;
        }

        if (
            e.toolEventInfo &&
            (e.toolEventInfo.type === "scale-stop"||
            e.toolEventInfo.type === "reshape-stop"||
            e.toolEventInfo.type === "move-stop")
            )
        {
            switchType(geometry);
        }

    });
```

