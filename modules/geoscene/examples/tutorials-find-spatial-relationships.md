# 查找空间关系

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/find-spatial-relationships/`

## 片段 1

```javascript
require([
    "geoscene/config",
    "geoscene/Map",
    "geoscene/views/MapView",

    "geoscene/Graphic",
    "geoscene/layers/GraphicsLayer",
    "geoscene/widgets/Sketch",
    "geoscene/geometry/geometryEngine"
], (geosceneConfig, Map, MapView, Graphic, GraphicsLayer, Sketch, geometryEngine) => {
```


## 片段 2

```javascript
<div id="viewDiv"></div>

    <div id="relationshipResults" class="geoscene-widget">
        <div><b>Spatial relationships</b></div>
        <div id="Contains"></div>
        <div id="Crosses"></div>
        <div id="Disjoint"></div>
        <div id="Equals"></div>
        <div id="Intersects"></div>
        <div id="Overlaps"></div>
        <div id="Touches"></div>
        <div id="Within"></div>
    </div>
```


## 片段 3

```javascript
const view = new MapView({
        map: map,
        center: [118.80500, 34.02700], //经度，纬度
        zoom: 12,
        container: "viewDiv"
    });

    const relationshipDiv = document.getElementById("relationshipResults");
    view.ui.add(relationshipDiv, "bottom-right");
```


## 片段 4

```javascript
.viewDiv {
        padding: 0;
        margin: 0;
        height: 100%;
        width: 100%;
    }

    .relationshipResults {
        width: 175px;
        padding: 10px;
    }
```


## 片段 5

```javascript
const view = new MapView({
        map: map,
        center: [118.80500, 34.02700], //经度，纬度
        zoom: 12,
        container: "viewDiv"
    });

    const relationshipDiv = document.getElementById("relationshipResults");
    view.ui.add(relationshipDiv, "bottom-right");

    const graphicsLayer = new GraphicsLayer();
    map.add(graphicsLayer);
```


## 片段 6

```javascript
const view = new MapView({
        map: map,
        center: [118.80500, 34.02700], //经度，纬度
        zoom: 12,
        container: "viewDiv"
    });

    const relationshipDiv = document.getElementById("relationshipResults");
    view.ui.add(relationshipDiv, "bottom-right");

    const graphicsLayer = new GraphicsLayer();
    map.add(graphicsLayer);

    const polyline = {
        type: "polyline",
        paths: [
            [13227000.704542402, 4032506.197638312],
            [13223540.698857695, 4034443.92109266],
            [13222135.94452635, 4032506.197638312],
            [13221470.479577951, 4033494.9524006792],
            [13221470.404932415, 4033494.9524006792]
        ],
        spatialReference: {
            wkid: 102100
        }
    };
    const simpleLineSymbol = {
        type: "simple-line",
        width: 2
    };
    const polylineGraphic = new Graphic({
        geometry: polyline,
        symbol: simpleLineSymbol
    });
    graphicsLayer.add(polylineGraphic);
```


## 片段 7

```javascript
const view = new MapView({
        map: map,
        center: [118.80500, 34.02700], //经度，纬度
        zoom: 12,
        container: "viewDiv"
    });

    const relationshipDiv = document.getElementById("relationshipResults");
    view.ui.add(relationshipDiv, "bottom-right");

    const graphicsLayer = new GraphicsLayer();
    map.add(graphicsLayer);

    const polyline = {
        type: "polyline",
            paths: [
                [13227000.704542402, 4032506.197638312],
                [13223540.698857695, 4034443.92109266],
                [13222135.94452635, 4032506.197638312],
                [13221470.479577951, 4033494.9524006792],
                [13221470.404932415, 4033494.9524006792]
            ],
        spatialReference: {
            wkid: 102100
        }
    };
    const simpleLineSymbol = {
        type: "simple-line",
        width: 2
    };
    const polylineGraphic = new Graphic({
        geometry: polyline,
        symbol: simpleLineSymbol
    });
    graphicsLayer.add(polylineGraphic);

    // Create a polygon geometry
    const polygon = {
        type: "polygon",
        rings: [
            [13228098.704542402, 4035365.9427463487],
            [13226362.225451587, 4035365.9427463487],
            [13226362.225451587, 4032059.2948176656],
            [13228098.704542402, 4032059.2948176656],
            [13228098.704542402, 4035365.9427463487]
        ],
        spatialReference: {
            wkid: 102100
        }
    };
    const simpleFillSymbol = {
        type: "simple-fill"
    };
    const polygonGraphic = new Graphic({
        geometry: polygon,
        symbol: simpleFillSymbol
    });

    graphicsLayer.add(polygonGraphic);
```


## 片段 8

```javascript
graphicsLayer.add(polygonGraphic);

    let selectedGraphics = [polygonGraphic, polylineGraphic];
```


## 片段 9

```javascript
let selectedGraphics = [polygonGraphic, polylineGraphic];

    const sketch = new Sketch({
        view: view,
        layer: graphicsLayer,
        updateOnGraphicClick: true,
        snappingOptions: {
            enabled: true,
            featureSources: [{
                layer: graphicsLayer
            }]
        },
        visibleElements: {
            createTools: {
                point: false
            },
            selectionTools: {
                "lasso-selection": false,
                "rectangle-selection": false,
            },
            settingsMenu: false,
            undoRedoMenu: false
        }
    });
```


## 片段 10

```javascript
const sketch = new Sketch({
        view: view,
        layer: graphicsLayer,
        updateOnGraphicClick: true,
        snappingOptions: {
            enabled: true,
            featureSources: [{
                layer: graphicsLayer
            }]
        },
        visibleElements: {
            createTools: {
                point: false
            },
            selectionTools: {
                "lasso-selection": false,
                "rectangle-selection": false,
            },
            settingsMenu: false,
            undoRedoMenu: false
        }
    });

    view.ui.add(sketch, "top-right");
```


## 片段 11

```javascript
view.ui.add(sketch, "top-right");

    function showSpatialRelationship(string, value) {
        const element = document.getElementById(string)
        if (value) {
            element.innerHTML = "<b>" + string + ": " + value + "</b>";
        } else {
            element.innerHTML = string + ": " + value;
        }
    }
```


## 片段 12

```javascript
view.ui.add(sketch, "top-right");

    function onGraphicUpdate() {

    }

    function showSpatialRelationship(string, value) {
        const element = document.getElementById(string)
        if (value) {
            element.innerHTML = "<b>" + string + ": " + value + "</b>";
        } else {
            element.innerHTML = string + ": " + value;
        }
    }
```


## 片段 13

```javascript
function onGraphicUpdate() {

        let geometry1 = selectedGraphics[0].geometry;
        let geometry2 = selectedGraphics[1].geometry;

    }
```


## 片段 14

```javascript
function onGraphicUpdate() {

        let geometry1 = selectedGraphics[0].geometry;
        let geometry2 = selectedGraphics[1].geometry;

        const contains = geometryEngine.contains(geometry1, geometry2);
        showSpatialRelationship("Contains", contains)

        const crosses = geometryEngine.crosses(geometry1, geometry2);
        showSpatialRelationship("Crosses", crosses)

        const disjoint = geometryEngine.disjoint(geometry1, geometry2);
        showSpatialRelationship("Disjoint", disjoint)

        const equals = geometryEngine.equals(geometry1, geometry2);
        showSpatialRelationship("Equals", equals)

        const intersects = geometryEngine.intersects(geometry1, geometry2);
        showSpatialRelationship("Intersects", intersects)

        const overlaps = geometryEngine.overlaps(geometry1, geometry2);
        showSpatialRelationship("Overlaps", overlaps)

        const touches = geometryEngine.touches(geometry1, geometry2);
        showSpatialRelationship("Touches", touches)

        const within = geometryEngine.within(geometry1, geometry2);
        showSpatialRelationship("Within", within)

    }
```


## 片段 15

```javascript
view.ui.add(sketch, "top-right");

    sketch.on(["update", "undo", "redo"], onGraphicUpdate);
```


## 片段 16

```javascript
sketch.on(["update", "undo", "redo"], onGraphicUpdate);

    sketch.on("create", (event) => {
        if (event.state === "start") {
            const arrVal = selectedGraphics.pop();
            graphicsLayer.remove(arrVal);
        }
        if (event.state === "complete") {
            selectedGraphics.unshift(event.graphic);

            onGraphicUpdate();

        }
    })
```


## 片段 17

```javascript
sketch.on("create", (event) => {
        if (event.state === "start") {
            const arrVal = selectedGraphics.pop();
            graphicsLayer.remove(arrVal);
        }
        if (event.state === "complete") {
            selectedGraphics.unshift(event.graphic);

            onGraphicUpdate();

        }
        })

        view.when(() => {
        sketch.update(polylineGraphic).then(onGraphicUpdate)
    });
```

