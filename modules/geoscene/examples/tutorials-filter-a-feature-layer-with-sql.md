# 使用 SQL 过滤要素图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/filter-a-feature-layer-with-sql/`

## 片段 1

```javascript
<script>
    require([
        "geoscene/config",
        "geoscene/Map",
        "geoscene/views/MapView",

        "geoscene/layers/FeatureLayer"

    ], function(geosceneConfig, Map, MapView, FeatureLayer) {
```


## 片段 2

```javascript
const view = new MapView({
        container: "viewDiv",
            map: map,
            center: [116.3,39.9], // Longitude, latitude
            zoom: 9
        });

        // Create a UI with the filter expressions
        const sqlExpressions = ["选择查询条件", "dj = '4A'", "dj = '3A'", "dj = '2A'", "dj = '1A'"];
```


## 片段 3

```javascript
// Create a UI with the filter expressions
        const sqlExpressions = ["选择查询条件", "dj = '4A'", "dj = '3A'", "dj = '2A'", "dj = '1A'"];

        // UI
        const selectFilter = document.createElement("select");
        selectFilter.setAttribute("class", "geoscene-widget geoscene-select");
        selectFilter.setAttribute("style", "width: 275px; font-family: Avenir Next W00; font-size: 1em;");

        sqlExpressions.forEach(function(sql){
            let option = document.createElement("option");
            option.value = sql;
            option.innerHTML = sql;
            selectFilter.appendChild(option);
        });
```


## 片段 4

```javascript
sqlExpressions.forEach(function(sql){
            let option = document.createElement("option");
            option.value = sql;
            option.innerHTML = sql;
            selectFilter.appendChild(option);
        });

        view.ui.add(selectFilter, "top-right");
```


## 片段 5

```javascript
view.ui.add(selectFilter, "top-right");

        // Add a feature layer to map with all features visible on client (no filter)
        const featureLayer = new FeatureLayer({
            url: "https://www.geosceneonline.cn/server/rest/services/Hosted/北京旅游地图/FeatureServer/0",
            outFields: ["*"],
            popupTemplate: {
            title: "{mc}",
            content: "等级: {dj}。地址: {dz}"
        },
        definitionExpression: "1=0"
    });
    map.add(featureLayer);
```


## 片段 6

```javascript
view.ui.add(selectFilter, "top-right");

        // Add a feature layer to map with all features visible on client (no filter)
        const featureLayer = new FeatureLayer({
            url: "https://www.geosceneonline.cn/server/rest/services/Hosted/北京旅游地图/FeatureServer/0",
            outFields: ["*"],
            popupTemplate: {
            title: "{mc}",
            content: "等级: {dj}。 地址: {dz}"
        },
        definitionExpression: "1=0"
    });
    map.add(featureLayer);

    // Server-side filter
    function setFeatureLayerFilter(expression) {
        featureLayer.definitionExpression = expression;
    }
```


## 片段 7

```javascript
// Server-side filter
    function setFeatureLayerFilter(expression) {
        featureLayer.definitionExpression = expression;
    }

    // Event listener
    selectFilter.addEventListener('change', function (event) {
        setFeatureLayerFilter(event.target.value);
    });
```

