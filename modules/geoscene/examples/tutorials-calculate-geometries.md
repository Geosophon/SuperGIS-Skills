# 计算几何

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/calculate-geometries/`

## 片段 1

```javascript
require([
        "geoscene/config",
        "geoscene/Map",
        "geoscene/views/MapView",
        "geoscene/Graphic",
        "geoscene/layers/GraphicsLayer",

        "geoscene/geometry/geometryEngine"

    ], function(geosceneConfig, Map, MapView, Graphic, GraphicsLayer, geometryEngine) {
```


## 片段 2

```javascript
<div id="viewDiv"></div>

<div id="controls" class="geoscene-widget">
    <button id="buffer" class="geoscene-button">缓冲区</button>
    <button id="intersect" class="geoscene-button">相交</button>
    <button id="union" class="geoscene-button">联合</button>
    <button id="reset" class="geoscene-button geoscene-button--secondary">重置</button>
</div>
```


## 片段 3

```javascript
html, body, .viewDiv {
        padding: 0;
        margin: 0;
        height: 100%;
        width: 100%;
        font-family: "Avenir Next"
    }

    .controls {
        width: 250px;
        padding: 0px 5px 0px 5px;
    }
    .geoscene-button {
        margin: 5px 0px 5px 0px;
    }
```


## 片段 4

```javascript
view.ui.add(document.getElementById("controls"), "top-right");
```


## 片段 5

```javascript
const graphicsLayer = new GraphicsLayer();

    const resultsLayer = new GraphicsLayer();
    map.addMany([graphicsLayer, resultsLayer]);
```


## 片段 6

```javascript
view.ui.add(document.getElementById("controls"), "top-right");

    let bufferGraphic;
    function createBuffer() {
        if (bufferGraphic) {
            return;
        }
```


## 片段 7

```javascript
let bufferGraphic;
    function createBuffer() {
        if (bufferGraphic) {
            return;
        }

        const buffer = geometryEngine.geodesicBuffer(
            pointGraphic.geometry,
            1,
            "kilometers"
        );
```


## 片段 8

```javascript
let bufferGraphic;
    function createBuffer() {
        if (bufferGraphic) {
            return;
        }

        const buffer = geometryEngine.geodesicBuffer(
            pointGraphic.geometry,
            1,
            "kilometers"
        );

        bufferGraphic = new Graphic({
            geometry: buffer,
            symbol: {
                type: "simple-fill",
                color: [227, 139, 79, 0.5],
                outline: {
                    color: [255, 255, 255, 255],
                },
            },
        });
        graphicsLayer.add(bufferGraphic);
    }
```


## 片段 9

```javascript
view.ui.add(document.getElementById("controls"), "top-right");

    document.getElementById("buffer").addEventListener("click", createBuffer);
```


## 片段 10

```javascript
bufferGraphic = new Graphic({
            geometry: buffer,
            symbol: {
                type: "simple-fill",
                color: [227, 139, 79, 0.5],
                outline: {
                    color: [255, 255, 255, 255],
                },
            },
        });
        graphicsLayer.add(bufferGraphic);
    }

    function resetGraphics() {
        graphicsLayer.remove(bufferGraphic);
        resultsLayer.removeAll();
        bufferGraphic = null;
    }
```


## 片段 11

```javascript
document.getElementById("buffer").addEventListener("click", createBuffer);

    document.getElementById("reset").addEventListener("click", resetGraphics);
```


## 片段 12

```javascript
function resetGraphics() {
        graphicsLayer.remove(bufferGraphic);
        resultsLayer.removeAll();
        bufferGraphic = null;
    }

    function findIntersect() {

    }
```


## 片段 13

```javascript
function findIntersect() {

        resultsLayer.removeAll();
        if (!bufferGraphic) {
            return;
        }

    }
```


## 片段 14

```javascript
function findIntersect() {

        resultsLayer.removeAll();
        if (!bufferGraphic) {
        return;
    }

    const intersectGeom = geometryEngine.intersect(polygonGraphic.geometry, bufferGraphic.geometry);

}
```


## 片段 15

```javascript
function findIntersect() {

        resultsLayer.removeAll();
        if (!bufferGraphic) {
            return;
        }

        const intersectGeom = geometryEngine.intersect(polygonGraphic.geometry, bufferGraphic.geometry);

        const intersectionGraphic = new Graphic({
            geometry: intersectGeom,
            symbol: {
                type: "simple-fill",
                style: "cross",
                color: "green",
                outline: {
                    color: "green"
                }
            }
        });
        resultsLayer.add(intersectionGraphic);

    }
```


## 片段 16

```javascript
document.getElementById("reset").addEventListener("click", resetGraphics);

    document.getElementById("intersect").addEventListener("click", findIntersect);
```


## 片段 17

```javascript
const intersectGeom = geometryEngine.intersect(polygonGraphic.geometry, bufferGraphic.geometry);

        const intersectionGraphic = new Graphic({
            geometry: intersectGeom,
            symbol: {
                type: "simple-fill",
                style: "cross",
                color: "green",
                outline: {
                    color: "green"
                }
            }
        });
        resultsLayer.add(intersectionGraphic);
    }

    function createUnion() {

    }
```


## 片段 18

```javascript
function createUnion() {

        resultsLayer.removeAll();
        if (!bufferGraphic) {
            return;
        }

    }
```


## 片段 19

```javascript
function createUnion() {

        resultsLayer.removeAll();
        if (!bufferGraphic) {
            return;
        }

        const unionGeom = geometryEngine.union(polygonGraphic.geometry, bufferGraphic.geometry);

    }
```


## 片段 20

```javascript
function createUnion() {

        resultsLayer.removeAll();
            if (!bufferGraphic) {
            return;
        }

        const unionGeom = geometryEngine.union(polygonGraphic.geometry, bufferGraphic.geometry);

        const unionGraphic = new Graphic({
            geometry: unionGeom,
            symbol: {
                type: "simple-fill",
                style: "cross",
                color: "green",
                outline: {
                    color: "green"
                }
            }
        });
        resultsLayer.add(unionGraphic);

    }
```


## 片段 21

```javascript
document.getElementById("buffer").addEventListener("click", createBuffer);

    document.getElementById("reset").addEventListener("click", resetGraphics);

    document.getElementById("intersect").addEventListener("click", findIntersect);

    document.getElementById("union").addEventListener("click", createUnion);
```

