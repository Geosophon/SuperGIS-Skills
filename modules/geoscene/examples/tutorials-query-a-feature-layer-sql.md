# 查询要素图层 (SQL)

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/query-a-feature-layer-sql/`

## 片段 1

```javascript
require([
    "geoscene/config",
    "geoscene/Map",
    "geoscene/views/MapView",
    "geoscene/layers/FeatureLayer",
    ], function(geosceneConfig, Map, MapView, FeatureLayer) {
})
```


## 片段 2

```javascript
const view = new MapView({
        container: "viewDiv",
        map: map,
        center: [116.3,39.9], //经度，纬度
        zoom: 9
    });

    // SQL query array
    const parcelLayerSQL = ["选择查询条件", "dj = '4A'", "dj = '3A'", "dj = '2A'", "dj = '1A'"];
    let whereClause = parcelLayerSQL[0];
```


## 片段 3

```javascript
// SQL query array
    const parcelLayerSQL = ["选择查询条件", "dj = '4A'", "dj = '3A'", "dj = '2A'", "dj = '1A'"];
    let whereClause = parcelLayerSQL[0];

    // Add SQL UI
    const select = document.createElement("select");
    select.setAttribute("class", "geoscene-widget geoscene-select");
    select.setAttribute("style", "width: 200px; font-family: 'Avenir Next'; font-size: 1em");
    parcelLayerSQL.forEach(function(query){
        let option = document.createElement("option");
        option.innerHTML = query;
        option.value = query;
        select.appendChild(option);
    });
```


## 片段 4

```javascript
// Add SQL UI
    const select = document.createElement("select");
    select.setAttribute("class", "geoscene-widget geoscene-select");
    select.setAttribute("style", "width: 200px; font-family: 'Avenir Next'; font-size: 1em");
    parcelLayerSQL.forEach(function(query){
        let option = document.createElement("option");
        option.innerHTML = query;
        option.value = query;
        select.appendChild(option);
    });

    view.ui.add(select, "top-right");
```


## 片段 5

```javascript
view.ui.add(select, "top-right");

    // Listen for changes
    select.addEventListener('change', (event) => {
        whereClause = event.target.value;
    });
```


## 片段 6

```javascript
// Listen for changes
    select.addEventListener('change', (event) => {
        whereClause = event.target.value;
    });

    // Get query layer and set up query
    const placeLayer = new FeatureLayer({
        url: "https://www.geosceneonline.cn/server/rest/services/Hosted/北京旅游地图/FeatureServer/0",
    });
```


## 片段 7

```javascript
// Get query layer and set up query
    const placeLayer = new FeatureLayer({
        url: "https://www.geosceneonline.cn/server/rest/services/Hosted/北京旅游地图/FeatureServer/0",
    });

    function queryFeatureLayer(extent) {

        const placeQuery = {
            where: whereClause, // Set by select element
            spatialRelationship: "intersects", // Relationship operation to apply
            geometry: extent, // Restricted to visible extent of the map
            outFields: ["dj","mc","dz"], // Attributes to return
            returnGeometry: true
        };

    }
```


## 片段 8

```javascript
function queryFeatureLayer(extent) {
        const placeQuery = {
            where: whereClause, // Set by select element
            spatialRelationship: "intersects", // Relationship operation to apply
            geometry: extent, // Restricted to visible extent of the map
            outFields: ["dj","mc","dz"], // Attributes to return
            returnGeometry: true
        };

        placeLayer.queryFeatures(placeQuery).then((results) => {
            console.log("Feature count: " + results.features.length)
        }).catch((error) => {
            console.log(error.error);
        });
    }
```


## 片段 9

```javascript
// Listen for changes
    select.addEventListener('change', (event) => {
        whereClause = event.target.value;
        queryFeatureLayer(view.extent);
    });
```


## 片段 10

```javascript
}).catch((error) => {
                console.log(error.error);
            });
        }

        function displayResults(results) {
        // Create a blue polygon
            const symbol = {
                type: "simple-mark",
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


## 片段 11

```javascript
const popupTemplate = {
            title: "景点 {mc}",
            content: "等级: {dj} <br> 地址: {dz} <"
        };

        // Assign styles and popup to features
        results.features.map((feature) => {
            feature.symbol = symbol;
            feature.popupTemplate = popupTemplate;
            return feature;
        });
```


## 片段 12

```javascript
// Assign styles and popup to features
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


## 片段 13

```javascript
placeLayer.queryFeatures(placeQuery ).then((results) => {
            console.log("Feature count: " + results.features.length)
            displayResults(results);
        }).catch((error) => {
            console.log(error.error);
        });
```

