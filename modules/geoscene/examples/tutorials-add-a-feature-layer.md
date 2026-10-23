# 添加要素图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/add-a-feature-layer/`

## 片段 1

```javascript
<script>
    require([
        "geoscene/config",
        "geoscene/Map",
        "geoscene/views/MapView",

        "geoscene/layers/FeatureLayer"
    ], function(geosceneConfig, Map, MapView, FeatureLayer) {

    });
</script>
```


## 片段 2

```javascript
const view = new MapView({
    container: "viewDiv",
    map: map,
    center: [-118.80543,34.02700],
    zoom: 13
});

//登山点 feature layer (points)
const trailheadsLayer = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trailheads/FeatureServer/0"
});
```


## 片段 3

```javascript
//登山点 feature layer (points)
const trailheadsLayer = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trailheads/FeatureServer/0"
});

map.add(trailheadsLayer);
```


## 片段 4

```javascript
map.add(trailheadsLayer);

//徒步路线 feature layer (lines)
const trailsLayer = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trails/FeatureServer/0"
});
```


## 片段 5

```javascript
//徒步路线 feature layer (lines)
const trailsLayer = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Trails/FeatureServer/0"
});

map.add(trailsLayer, 0);
```


## 片段 6

```javascript
map.add(trailsLayer, 0);

// 公园和广场 (polygons)
const parksLayer = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Parks_and_Open_Space/FeatureServer/0"
});
```


## 片段 7

```javascript
// 公园和广场 (polygons)
const parksLayer = new FeatureLayer({
    url: "https://services3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Parks_and_Open_Space/FeatureServer/0"
});

map.add(parksLayer, 0);
```

