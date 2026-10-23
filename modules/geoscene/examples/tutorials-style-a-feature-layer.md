# 样式化要素图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/style-a-feature-layer/`

## 片段 1

```javascript
require([
"geoscene/config",
"geoscene/Map",
"geoscene/views/MapView",

"geoscene/layers/FeatureLayer"

], function(geosceneConfig, Map, MapView, FeatureLayer ) {
}
```


## 片段 2

```javascript
const view = new MapView({
    container: "viewDiv",
    map: map,
    center: [-118.80543,34.02700], //经度，纬度
    zoom: 13
});

const trailheadsRenderer = {
    "type": "simple",
    "symbol": {
        "type": "picture-marker",
        "url": "http://doc.geoscene.cn/resources/images/Symbols/NPS/npsPictograph_0231b.png",
        "width": "18px",
        "height": "18px"
    }
}
```


## 片段 3

```javascript
const trailheadsRenderer = {
    "type": "simple",
    "symbol": {
        "type": "picture-marker",
        "url": "http://doc.geoscene.cn/resources/images/Symbols/NPS/npsPictograph_0231b.png",
        "width": "18px",
        "height": "18px"
    }
}

const trailheadsLabels = {
    symbol: {
        type: "text",
        color: "#FFFFFF",
        haloColor: "#5E8D74",
        haloSize: "2px",
        font: {
            size: "12px",
            family: "Noto Sans",
            style: "italic",
            weight: "normal"
        }
    },

    labelPlacement: "above-center",
    labelExpressionInfo: {
        expression: "$feature.TRL_NAME"
    }
};
```


## 片段 4

```javascript
labelPlacement: "above-center",
    labelExpressionInfo: {
        expression: "$feature.TRL_NAME"
    }
};

// Create the layer and set the renderer
const trailheads = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trailheads/FeatureServer/0",
    renderer: trailheadsRenderer,
    labelingInfo: [trailheadsLabels]
});

map.add(trailheads);
```


## 片段 5

```javascript
map.add(trailheads);

    // Define a unique value renderer and symbols
    const trailsRenderer = {
        type: "simple",
        symbol: {
            color: "#BA55D3",
            type: "simple-line",
            style: "solid"
        },
```


## 片段 6

```javascript
// Define a unique value renderer and symbols
    const trailsRenderer = {
        type: "simple",
        symbol: {
        color: "#BA55D3",
        type: "simple-line",
        style: "solid"
    },

    visualVariables: [{
        type: "size",
        field: "ELEV_GAIN",
        minDataValue: 0,
        maxDataValue: 2300,
        minSize: "3px",
        maxSize: "7px"
    }]
};
```


## 片段 7

```javascript
visualVariables: [{
        type: "size",
        field: "ELEV_GAIN",
        minDataValue: 0,
        maxDataValue: 2300,
        minSize: "3px",
        maxSize: "7px"
    }]
};

// Create the layer and set the renderer
const trails = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trails/FeatureServer/0",
    renderer: trailsRenderer,
    opacity: 0.75
});

// Add the layer
map.add(trails,0);
```


## 片段 8

```javascript
// Add the layer
map.add(trails,0);

// Add bikes only trails
const bikeTrailsRenderer = {
    type: "simple",
    symbol: {
        type: "simple-line",
        style: "short-dot",
        color: "#FF91FF",
        width: "1px"
    }
};
```


## 片段 9

```javascript
// Add bikes only trails
const bikeTrailsRenderer = {
    type: "simple",
    symbol: {
        type: "simple-line",
        style: "short-dot",
        color: "#FF91FF",
        width: "1px"
    }
};

const bikeTrails = new FeatureLayer({
    url:"https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trails/FeatureServer/0",
    renderer: bikeTrailsRenderer,
    definitionExpression: "USE_BIKE = 'YES'"
});

map.add(bikeTrails, 1);
```


## 片段 10

```javascript
map.add(bikeTrails, 1);

// Add parks with a class breaks renderer and unique symbols
function createFillSymbol(value, color) {
    return {
        "value": value,
        "symbol": {
            "color": color,
            "type": "simple-fill",
            "style": "solid",
            "outline": {
                "style": "none"
            }
        },
        "label": value
    };
}
```


## 片段 11

```javascript
// Add parks with a class breaks renderer and unique symbols
function createFillSymbol(value, color) {
    return {
        "value": value,
        "symbol": {
            "color": color,
            "type": "simple-fill",
            "style": "solid",
            "outline": {
                "style": "none"
            }
        },
        "label": value
    };
}

const openSpacesRenderer = {
    type: "unique-value",
    field: "TYPE",
    uniqueValueInfos: [
        createFillSymbol("Natural Areas", "#9E559C"),
        createFillSymbol("Regional Open Space", "#A7C636"),
        createFillSymbol("Local Park", "#149ECE"),
        createFillSymbol("Regional Recreation Park", "#ED5151")
    ]
};
```


## 片段 12

```javascript
const openSpacesRenderer = {
    type: "unique-value",
    field: "TYPE",
    uniqueValueInfos: [
        createFillSymbol("Natural Areas", "#9E559C"),
        createFillSymbol("Regional Open Space", "#A7C636"),
        createFillSymbol("Local Park", "#149ECE"),
        createFillSymbol("Regional Recreation Park", "#ED5151")
    ]
};

// Create the layer and set the renderer
const openspaces = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Parks_and_Open_Space/FeatureServer/0",
    renderer: openSpacesRenderer,
    opacity: 0.2
});

// Add the layer
map.add(openspaces,0);
```

