# 添加矢量切片图层

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/tutorials/add-a-vector-tile-layer/`

## 片段 1

```javascript
], function (geosceneConfig, Map, VectorTileLayer, MapView) {
        const vtlLayer = new VectorTileLayer({
            url: "https://vectortileservices3.arcgis.com/GVgbJbqm8hXASVYi/arcgis/rest/services/Santa_Monica_Mountains_Parcels_VTL/VectorTileServer/"
        });
```


## 片段 2

```javascript
const map = new Map({
            basemap: "tianditu-vector",
            layers: [vtlLayer]
        });
```

