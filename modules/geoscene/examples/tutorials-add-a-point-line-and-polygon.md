# 添加点、线和面

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/add-a-point-line-and-polygon/`

## 片段 1

```javascript
require([
    "geoscene/config",
    "geoscene/Map",
    "geoscene/views/MapView",
    "geoscene/Graphic",
    "geoscene/layers/GraphicsLayer"
], function(geosceneConfig,Map, MapView, Graphic, GraphicsLayer) {

})
```


## 片段 2

```javascript
const view = new MapView({
    map: map,
    center: [116.8,39], //经度，纬度
    zoom: 13,
    container: "viewDiv"
});

const graphicsLayer = new GraphicsLayer();
map.add(graphicsLayer);
```


## 片段 3

```javascript
const graphicsLayer = new GraphicsLayer();
map.add(graphicsLayer);

const point = { //Create a point
    type: "point",
    longitude: 116.80657463861,
    latitude: 39.0005930608889
};
const simpleMarkerSymbol = {
    type: "simple-marker",
    color: [226, 119, 40],
    outline: {
        color: [255, 255, 255],
        width: 1
    }
};
```


## 片段 4

```javascript
const point = { //Create a point
    type: "point",
    longitude: 116.80657463861,
    latitude: 39.0005930608889
    };
    const simpleMarkerSymbol = {
    type: "simple-marker",
    color: [226, 119, 40],
    outline: {
        color: [255, 255, 255],
        width: 1
    }
};

const pointGraphic = new Graphic({
geometry: point,
symbol: simpleMarkerSymbol
});
graphicsLayer.add(pointGraphic);
```


## 片段 5

```javascript
const pointGraphic = new Graphic({
    geometry: point,
    symbol: simpleMarkerSymbol
});
graphicsLayer.add(pointGraphic);

// Create a line geometry
const polyline = {
    type: "polyline",
    paths: [
        [116.821527826096, 39.0139576938577], //经度，纬度
        [116.814893761649, 39.0080602407843], //经度，纬度
        [116.808878330345, 39.0016642996246] //经度，纬度
    ]
};
const simpleLineSymbol = {
    type: "simple-line",
    color: [226, 119, 40],
    width: 2
};
```


## 片段 6

```javascript
// Create a line geometry
const polyline = {
    type: "polyline",
    paths: [
        [116.821527826096, 39.0139576938577], //经度，纬度
        [116.814893761649, 39.0080602407843], //经度，纬度
        [116.808878330345, 39.0016642996246] //经度，纬度
    ]
};
const simpleLineSymbol = {
    type: "simple-line",
    color: [226, 119, 40],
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
const polylineGraphic = new Graphic({
    geometry: polyline,
    symbol: simpleLineSymbol
});
graphicsLayer.add(polylineGraphic);

// Create a polygon geometry
const polygon = {
    type: "polygon",
    rings: [
        [116.818984489994, 39.0137559967283], //经度，纬度
        [116.806796597377, 39.0215816298725], //经度，纬度
        [116.791432890735, 39.0163883241613], //经度，纬度
        [116.79596686535, 39.008564864635], //经度，纬度
        [116.808558110679, 39.0035027131376] //经度，纬度
    ]
};

const simpleFillSymbol = {
    type: "simple-fill",
    color: [227, 139, 79, 0.8], , opacity 80%
    outline: {
        color: [255, 255, 255],
        width: 1
    }
};
```


## 片段 8

```javascript
// Create a polygon geometry
const polygon = {
    type: "polygon",
    rings: [
        [116.818984489994, 39.0137559967283], //经度，纬度
        [116.806796597377, 39.0215816298725], //经度，纬度
        [116.791432890735, 39.0163883241613], //经度，纬度
        [116.79596686535, 39.008564864635], //经度，纬度
        [116.808558110679, 39.0035027131376] //经度，纬度
    ]
};

const simpleFillSymbol = {
    type: "simple-fill",
    color: [227, 139, 79, 0.8], , opacity 80%
    outline: {
        color: [255, 255, 255],
        width: 1
    }
};

const polygonGraphic = new Graphic({
    geometry: polygon,
    symbol: simpleFillSymbol,
});
graphicsLayer.add(polygonGraphic);
```


## 片段 9

```javascript
const simpleFillSymbol = {
    type: "simple-fill",
    color: [227, 139, 79, 0.8], , opacity 80%
    outline: {
        color: [255, 255, 255],
        width: 1
    }
};

const popupTemplate = {
    title: "{Name}",
    content: "{Description}"
}
const attributes = {
    Name: "Graphic",
    Description: "I am a polygon"
}
```


## 片段 10

```javascript
const polygonGraphic = new Graphic({
    geometry: polygon,
    symbol: simpleFillSymbol,

    attributes: attributes,
    popupTemplate: popupTemplate
});
graphicsLayer.add(polygonGraphic);
```

