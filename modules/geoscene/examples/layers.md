# 图层简介

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/layers/`

## 片段 1

```javascript
{
    "places": [
        {
            "id": 1,
            "address": "地址A",
            "longitude": 118.24354,
            "latitude": 34.05389
        },
        {
            "id": 2,
            "address": "地址B",
            "longitude": 118.31966,
            "latitude": 34.13375
        }
    ]
}
```


## 片段 2

```javascript
var graphics = places.map(function (place) {
    return new Graphic({
            attributes: {
                ObjectId: place.id,
                address: place.address
            },
            geometry: {
                type: "point",
                longitude: place.longitude,
                latitude: place.latitude
            },
            symbol: {
                // autocasts as new SimpleMarkerSymbol()
                type: "simple-marker",
                color: [226, 119, 40],
                outline: {
                // autocasts as new SimpleLineSymbol()
                color: [255, 255, 255],
                width: 2
            }
        }
    });
});
```


## 片段 3

```javascript
var featureLayer = new FeatureLayer({
    source: graphics,
    renderer: {
        type: "simple", // autocasts as new SimpleRenderer()
        symbol: { // autocasts as new SimpleMarkerSymbol()
        type: "simple-marker",
        color: "#102A44",
        outline: { // autocasts as new SimpleLineSymbol()
            color: "#598DD8",
            width: 2
        }}
    },
    popupTemplate: { // autocasts as new PopupTemplate()
        title: "地名",
        content: [{
            type: "fields",
        fieldInfos: [{
            fieldName: "address",
            label: "Address",
            visible: true
        }]
    }]},
    objectIdField: "ObjectID", // This must be defined when creating a layer from `Graphic` objects
    fields: [{
        name: "ObjectID",
        alias: "ObjectID",
        type: "oid"
    },
    {
        name: "address",
        alias: "address",
        type: "string"
    }]
});

map.layers.add(featureLayer);
```


## 片段 4

```javascript
var layer = new FeatureLayer({
    url: "{FeatureServiceLayerURL}"
});

map.layers.add(layer);
```


## 片段 5

```javascript
var layer = new FeatureLayer({
    portalItem: {
        id: "{itemID}",
        portal: "https://www.geosceneonline.cn/geoscene" // 默认值，GeoScene Online门户
    }
});

map.layers.add(layer);
```


## 片段 6

```javascript
var pointGraphic = new Graphic({
    attributes: {
        name: "地名A",
        address: "地址A"
    },
    geometry: {
        type: "point", // autocasts as new Point()
        longitude: 118.24354,
        latitude: 34.05389
    },
    symbol: {
        type: "simple-marker", // autocasts as new SimpleMarkerSymbol()
        color: [ 226, 119, 40 ],
        outline: { // autocasts as SimpleLineSymbol()
            color: [ 255, 255, 255 ],
            width: 2
        }
    },
    popupTemplate: { // autocasts as new PopupTemplate()
        title: "地名",
        content: [{
            type: "fields",
            fieldInfos: [{
                fieldName: "name",
                label: "Name",
                visible: true
            },
            {
                fieldName: "address",
                label: "Address",
                visible: true
            }]
        }]
    },
});

var graphicsLayer = new GraphicsLayer({
    graphics: [ pointGraphic ]
});

map.layers.add(graphicsLayer);
```


## 片段 7

```javascript
var earthquakesLayer = new CSVLayer({
    url: "https://mgHostName.geoscene/test/earthquake.csv",
    latitudeField: "latitude", // Defaults to "latitude"
    longitudeField: "longitude" // Defaults to "longitude"
});

map.layers.add(earthquakesLayer)
```


## 片段 8

```javascript
var Map = new Map({
    basemap: "tianditu-vector"
})
```

