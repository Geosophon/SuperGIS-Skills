# 查询要素图层 (空间)

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/query-a-feature-layer-spatial/`

## 片段 1

```javascript
"geoscene/config",
    "geoscene/Map",
    "geoscene/views/MapView",

    "geoscene/widgets/Sketch",
    "geoscene/layers/GraphicsLayer",
    "geoscene/layers/FeatureLayer"

    ], function(geosceneConfig, Map, MapView, Sketch, GraphicsLayer, FeatureLayer) {
```


## 片段 2

```javascript
const view = new MapView({
            container: "viewDiv",
            map: map,
            center: [116.3,39.9], //经度，纬度
            zoom: 9
        });

        // Add sketch widget
        const graphicsLayerSketch = new GraphicsLayer();
        map.add(graphicsLayerSketch);
```


## 片段 3

```javascript
// Add sketch widget
        const graphicsLayerSketch = new GraphicsLayer();
        map.add(graphicsLayerSketch);

        const sketch = new Sketch({
            layer: graphicsLayerSketch,
            view: view,
            creationMode: "update" // Auto-select
        });

        view.ui.add(sketch, "top-right");
```


## 片段 4

```javascript
view.ui.add(sketch, "top-right");

        // Add sketch events to listen for and execute query
        sketch.on("update", (event) => {

        });
```


## 片段 5

```javascript
// Add sketch events to listen for and execute query
        sketch.on("update", (event) => {

        });

        // Reference query layer
        const placeLayer = new FeatureLayer({
            url: "https://www.geosceneonline.cn/server/rest/services/Hosted/北京旅游地图/FeatureServer/0",
        });
```


## 片段 6

```javascript
// Reference query layer
        const placeLayer = new FeatureLayer({
            url: "https://www.geosceneonline.cn/server/rest/services/Hosted/北京旅游地图/FeatureServer/0",
        });

        function queryFeaturelayer(geometry) {
            const placeQuery = {
                spatialRelationship: "intersects", // Relationship operation to apply
                geometry: geometry, // The sketch feature geometry
                outFields: ["mc","dj","dz",], // Attributes to return
                returnGeometry: true
            };
        }
```


## 片段 7

```javascript
function queryFeaturelayer(geometry) {

            const placeQuery = {
                spatialRelationship: "intersects", // Relationship operation to apply
                geometry: geometry, // The sketch feature geometry
                outFields: ["dj","mc","dz",], // Attributes to return
                returnGeometry: true
            };

            placeLayer.queryFeatures(placeQuery )
            .then((results) => {
                console.log("Feature count: " + results.features.length)
            }).catch((error) => {
                console.log(error);
            });
        }
```


## 片段 8

```javascript
// Add sketch events to listen for and execute query
        sketch.on("update", (event) => {

            // Create
            if (event.state === "start") {
                queryFeaturelayer(event.graphics[0].geometry);
            }
            if (event.state === "complete"){
                graphicsLayerSketch.remove(event.graphics[0]); // Clear the graphic when a user clicks off of it or sketches new one
            }
            // Change
            if (event.toolEventInfo && (event.toolEventInfo.type === "scale-stop"|| event.toolEventInfo.type === "reshape-stop"|| event.toolEventInfo.type === "move-stop")) {
                queryFeaturelayer(event.graphics[0].geometry);
            }

        });
```


## 片段 9

```javascript
const placeQuery = {
                spatialRelationship: "intersects", // Relationship operation to apply
                geometry: geometry, // The sketch feature geometry
                outFields: ["dj","mc","dz"], // Attributes to return
                returnGeometry: true
            };

        }

        // Show features (graphics)
        function displayResults(results) {

            // Create a blue polygon
            const symbol = {
                type: "simple-marker",
                style: "circle",
                size: "10px",
                color: [ 20, 130, 200, 0.5 ],
                outline: {
                    color: "white",
                    width: .5
                },
            };

            const popupTemplate = {
                title: "景点 {mc}",
                content: "等级: {dj} <br> 地址: {dz} <br>"
            };
        }
```


## 片段 10

```javascript
const popupTemplate = {
                title: "景点 {mc}",
                content: "等级: {dj} <br> 地址: {dz} <br>"
            };

            // Set symbol and popup
            results.features.map((feature) => {
                feature.symbol = symbol;
                feature.popupTemplate = popupTemplate;
                return feature;
            });
```


## 片段 11

```javascript
// Set symbol and popup
            results.features.map((feature) => {
                feature.symbol = symbol;
                feature.popupTemplate = popupTemplate;
                return feature;
            });

            // Clear display
            view.closePopup();
            view.graphics.removeAll();
            // Add features to graphics layer
            view.graphics.addMany(results.features);
```


## 片段 12

```javascript
placeLayer.queryFeatures(placeQuery)
            .then((results) => {
                console.log("Feature count: " + results.features.length)
                displayResults(results);
            })
```

