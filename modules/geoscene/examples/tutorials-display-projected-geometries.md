# 显示投影几何

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/display-projected-geometries/`

## 片段 1

```html
<html>
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
        <title>Display projected geometries</title>
        <style>
            html,
            body,
            #viewDiv {
                padding: 0;
                margin: 0;
                height: 100%;
                width: 100%;
                background-color: \#ffffff;
            }
            #wkid {
                position: absolute;
                top: 15px;
                right: 15px;
                width: 220px;
                font-family: "Avenir Next";
                font-size: 1em;
            }
        </style>
        <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css" />
        <script src="https://js.geoscene.cn/4.32"></script>

    </head>
    <body>
        <div id="viewDiv"></div>
        <select id="wkid" class="geoscene-widget geoscene-select">

            <option value="3857" disabled>Select a projection</option>
            <optgroup label="Equidistant (maintain length)">
                <option value="4326" selected>WGS84 (GCS) -> pseudo Plate Carrée (Cylindrical)</option>

            </optgroup>

            <optgroup label="Compromise (distort all)">
                <option value="3857">Web Mercator Auxiliary Sphere (Cylindrical)</option>

            </optgroup>
        </select>
    </body>
</html>
```


## 片段 2

```javascript
<script>
    require([
        "geoscene/views/MapView",
        "geoscene/Map",
        "geoscene/request",
        "geoscene/geometry/SpatialReference",
        "geoscene/Graphic",
        "geoscene/geometry/Point",
        "geoscene/geometry/Polyline",
        "geoscene/layers/GeoJSONLayer",
        "geoscene/geometry/geometryEngine",
        "geoscene/geometry/projection",
    ], (
        MapView,
        Map,
        geosceneRequest,
        SpatialReference,
        Graphic,
        Point,
        Polyline,
        GeoJSONLayer,
        geometryEngine,
        projection
    ) => {

    });
</script>
```


## 片段 3

```javascript
"geoscene/views/MapView",
        "geoscene/Map",
        "geoscene/request",
        "geoscene/geometry/SpatialReference",
        "geoscene/Graphic",
        "geoscene/geometry/Point",
        "geoscene/geometry/Polyline",
        "geoscene/layers/GeoJSONLayer",
        "geoscene/geometry/geometryEngine",
        "geoscene/geometry/projection",
    ], (
        MapView,
        Map,
        geosceneRequest,
        SpatialReference,
        Graphic,
        Point,
        Polyline,
        GeoJSONLayer,
        geometryEngine,
        projection
    ) => {

        let spatialReference;
        let view;
```


## 片段 4

```javascript
"geoscene/views/MapView",
        "geoscene/Map",
        "geoscene/request",
        "geoscene/geometry/SpatialReference",
        "geoscene/Graphic",
        "geoscene/geometry/Point",
        "geoscene/geometry/Polyline",
        "geoscene/layers/GeoJSONLayer",
        "geoscene/geometry/geometryEngine",
        "geoscene/geometry/projection",
    ], (
        MapView,
        Map,
        geosceneRequest,
        SpatialReference,
        Graphic,
        Point,
        Polyline,
        GeoJSONLayer,
        geometryEngine,
        projection
    ) => {

        let spatialReference;
        let view;

        const polySym = {
            type: "simple-fill", // autocasts as new SimpleFillSymbol()
            color: [150, 130, 220, 0.85],
            outline: {
                color: "gray",
                width: 0.5,
            },
        };

        const pointSym = {
            type: "simple-marker", // autocasts as new SimpleMarkerSymbol()
            color: "red",
            outline: {
                color: "white",
                width: 0.5,
            },
            size: 5,
        };
```


## 片段 5

```javascript
const pointSym = {
        type: "simple-marker", // autocasts as new SimpleMarkerSymbol()
        color: "red",
        outline: {
            color: "white",
            width: 0.5,
        },
        size: 5,
    };

    const projectionBoundary = {
        symbol: {
            type: "simple-fill",
            color: null,
            outline: {
                width: 0.5,
                color: [50, 50, 50, 0.75],
                style: "dash",
            },
        },
        geometry: {
            type: "extent",
            xmin: -180,
            xmax: 180,
            ymin: -90,
            ymax: 90,
            spatialReference: SpatialReference.WGS84,
        },
    };
```


## 片段 6

```javascript
const projectionBoundary = {
        symbol: {
            type: "simple-fill",
            color: null,
            outline: {
                width: 0.5,
                color: [50, 50, 50, 0.75],
                style: "dash",
            },
        },
        geometry: {
            type: "extent",
            xmin: -180,
            xmax: 180,
            ymin: -90,
            ymax: 90,
            spatialReference: SpatialReference.WGS84,
        },
    };

    const countriesGeoJson = new GeoJSONLayer({
        url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/ArcGIS/rest/services/World_Countries_(Generalized)/FeatureServer/0/query?where=1%3D1&outFields=\*&f=geojson",
        copyright: "Esri",
        spatialReference: {
            wkid: 4326,
        },
        renderer: {
            type: "simple",
            symbol: {
                type: "simple-fill",
                color: [255, 255, 255, 1],
                outline: {
                    width: 0.5,
                    color: [100, 70, 170, 0.75],
                },
            },
        },
    });
```


## 片段 7

```javascript
const countriesGeoJson = new GeoJSONLayer({
        url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/ArcGIS/rest/services/World_Countries_(Generalized)/FeatureServer/0/query?where=1%3D1&outFields=\*&f=geojson",
        copyright: "Esri",
        spatialReference: {
            wkid: 4326,
        },
        renderer: {
            type: "simple",
            symbol: {
                type: "simple-fill",
                color: [255, 255, 255, 1],
                outline: {
                    width: 0.5,
                    color: [100, 70, 170, 0.75],
                },
            },
        },
    });

    const map = new Map({
        layers: [countriesGeoJson],
    });
```


## 片段 8

```javascript
const map = new Map({
        layers: [countriesGeoJson],
    });

    function getSpatialReference(wkid) {
        return new SpatialReference({
            wkid: wkid,
        });
    }
```


## 片段 9

```javascript
const map = new Map({
        layers: [countriesGeoJson],
    });

    const wkidSelect = document.getElementById("wkid");
    spatialReference = getSpatialReference(wkidSelect.value);
```


## 片段 10

```javascript
const wkidSelect = document.getElementById("wkid");
    spatialReference = getSpatialReference(wkidSelect.value);

    wkidSelect.addEventListener("change", (event) => {
        spatialReference = getSpatialReference(event.target.value);

    });
```


## 片段 11

```javascript
wkidSelect.addEventListener("change", (event) => {
        spatialReference = getSpatialReference(event.target.value);

    });

    let center = new Point({
        latitude: 30,
        longitude: -10,
        spatialReference: {
            wkid:4326,
        },
    });
```


## 片段 12

```javascript
let center = new Point({
        latitude: 30,
        longitude: -10,
        spatialReference: {
            wkid: 4326,
        },
    });

    function createViewWithSpatialReference(){

    }
```


## 片段 13

```javascript
function createViewWithSpatialReference(){

        if (view) {
            view.map = null;
            view.destroy();
        }

    }
```


## 片段 14

```javascript
function createViewWithSpatialReference(){

        if (view) {
            view.map = null;
            view.destroy();
        }

        view = new MapView({
            container: "viewDiv",
            map: map,
            spatialReference: spatialReference,
            center: center, //Need to use projection engine
            scale: 150000000,
        });

    }
```


## 片段 15

```javascript
view = new MapView({
        container: "viewDiv",
        map: map,
        spatialReference: spatialReference,
        center: center, //Need to use projection engine
        scale: 150000000,
    });

    view.graphics.add(projectionBoundary);
    view.ui.add(wkidSelect, "top-right");
```


## 片段 16

```javascript
let center = new Point({
        latitude: 30,
        longitude: -10,
        spatialReference: {
            wkid: 4326,
        },
    });

    createViewWithSpatialReference();
```


## 片段 17

```javascript
wkidSelect.addEventListener("change", (event) => {
            spatialReference = getSpatialReference(event.target.value);

            createViewWithSpatialReference();

        });
```


## 片段 18

```javascript
<option value="3857" disabled>Select a projection</option>
        <optgroup label="Equidistant (maintain length)">
            <option value="4326" selected>WGS84 (GCS) -> pseudo Plate Carrée (Cylindrical)</option>

            <option value="54028">World Cassini (Cylindrical)</option>
            <option value="54027">World Equidistant conic (Conic)</option>

        </optgroup>

        <optgroup label="Conformal (maintain angles)">
            <option value="54026">World Stereographic (Azimuthal)</option>
        </optgroup>
        <optgroup label="Equal-area (maintain area)">
            <option value="54010">World Eckert VI (Pseudocylindrical)</option>
            <option value="54008">World Sinusoidal (Pseudocylindrical)</option>
        </optgroup>
        <optgroup label="Gnomonic (distances)">
            <option value="102034">North Pole Gnomonic (Azimuthal)</option>
        </optgroup>

        <optgroup label="Compromise (distort all)">
            <option value="3857">Web Mercator Auxiliary Sphere (Cylindrical)</option>

            <option value="54016">World Gall Stereographic (Cylindrical)</option>
            <option value="54042">World Winkel Tripel (Pseudoazimuthal)</option>
            <option value="54050">World Fuller / Dymaxion map (Polyhedral)</option>
```


## 片段 19

```javascript
let center = new Point({
        latitude: 30,
        longitude: -10,
        spatialReference: {
            wkid: 4326,
        },
    });

    createViewWithSpatialReference();

    async function createViewWithSpatialReference() {

        await projection.load();

        if (view) {
            view.map = null;
            view.destroy();
        }

        view = new MapView({
            container: "viewDiv",
            map: map,
            spatialReference: spatialReference,
            center: center, //Need to use projection engine
            scale: 150000000,
        });

        view.graphics.add(projectionBoundary);
        view.ui.add(wkidSelect, "top-right");

    }
```


## 片段 20

```javascript
async function createViewWithSpatialReference() {

    await projection.load();

    center = projection.project(center, spatialReference);
```


## 片段 21

```javascript
function getSpatialReference(wkid) {
        return new SpatialReference({
            wkid: wkid,
        });
    }

    function displayCoordinates(point) {

        const popupTemplate = {
            title: `WKID: ${point.spatialReference.wkid}`,
            content: `<b>X:</b> ${point.x.toFixed(5)}| <b>Y:</b> ${point.y.toFixed(
            5
            )}`,
            overwriteActions: true,
        };
        view.popup.dockOptions = {
            buttonEnabled: false,
        };
        view.popup.visibleElements = {
            closeButton: false,
            featureNavigation: false,
        };
    }
```


## 片段 22

```javascript
function displayCoordinates(point) {

        const popupTemplate = {
            title: `WKID: ${point.spatialReference.wkid}`,
            content: `<b>X:</b> ${point.x.toFixed(5)}| <b>Y:</b> ${point.y.toFixed(
            5
            )}`,
            overwriteActions: true,
        };
        view.popup.dockOptions = {
            buttonEnabled: false,
        };
        view.popup.visibleElements = {
            closeButton: false,
            featureNavigation: false,
        };

        const graphic = new Graphic({
            geometry: point,
            popupTemplate: popupTemplate,
        });
        view.graphics.add(graphic);
        view.openPopup({
            features: [graphic],
        });
    }
```


## 片段 23

```javascript
view = new MapView({
            container: "viewDiv",
            map: map,
            spatialReference: spatialReference,
            center: center, //Need to use projection engine
            scale: 150000000,
        });

        view.graphics.add(projectionBoundary);
        view.ui.add(wkidSelect, "top-right");

        view.when(() => {
            displayCoordinates(center);
        });
```


## 片段 24

```javascript
function displayCoordinates(point) {

            const popupTemplate = {
                title: `WKID: ${point.spatialReference.wkid}`,
                content: `<b>X:</b> ${point.x.toFixed(5)}| <b>Y:</b> ${point.y.toFixed(
                5
                )}`,
                overwriteActions: true,
            };
            view.popup.dockOptions = {
                buttonEnabled: false,
            };
            view.popup.visibleElements = {
                closeButton: false,
                featureNavigation: false,
            };

            const graphic = new Graphic({
                geometry: point,
                popupTemplate: popupTemplate,
            });
            view.graphics.add(graphic);
            view.openPopup({
                features: [graphic],
            });

        }

        function bufferPoint(point) {
            if ([3857, 4326].indexOf(point.spatialReference.wkid) === -1) {
                point = projection.project(point, getSpatialReference(4326));
                if (!point) {
                    return;
                }
            }
        }
```


## 片段 25

```javascript
function bufferPoint(point) {
            if ([3857, 4326].indexOf(point.spatialReference.wkid) === -1) {
                point = projection.project(point, getSpatialReference(4326));
                if (!point) {
                    return;
                }
            }

            const buffer = geometryEngine.geodesicBuffer(point, 1000, "kilometers");

        }
```


## 片段 26

```javascript
if (point && buffer) {

            // Avoid removing the map projection boundary
            view.graphics.removeMany([
                view.graphics.getItemAt(2),
                view.graphics.getItemAt(3),
            ]);

        }
```


## 片段 27

```javascript
if (point && buffer) {

            // Avoid removing the map projection boundary
            view.graphics.removeMany([
                view.graphics.getItemAt(2),
                view.graphics.getItemAt(3),
            ]);

            const bufferGraphic = {
                geometry: buffer,
                symbol: polySym,
            };
            view.graphics.addMany([
                bufferGraphic,
                {
                geometry: point,
                symbol: pointSym,
                },
            ]);

        }
```


## 片段 28

```javascript
const graphic = new Graphic({
            geometry: point,
            popupTemplate: popupTemplate,
        });
        view.graphics.add(graphic);
        view.openPopup({
            features: [graphic],
        });

    }

    function createBuffer(event) {
        let point = view.toMap({
            x: event.x,
            y: event.y,
        });
        if (point) {
            bufferPoint(point);
        }
    }
```


## 片段 29

```javascript
view = new MapView({
        container: "viewDiv",
        map: map,
        spatialReference: spatialReference,
        center: center, //Need to use projection engine
        scale: 150000000,
    });

    view.graphics.add(projectionBoundary);
    view.ui.add(wkidSelect, "top-right");

    view.when(() => {
        displayCoordinates(center);
    });

    view.on("pointer-move", (event) => {
        createBuffer(event);
    });
```

