# 稀疏化

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/high-density-data/thinning/`

## 片段 1

```javascript
const highwaysLayer = new FeatureLayer({
        portalItem: {
            id: "af989f50f24040e4890dce13ee1b1561"
        },
        minScale: 1000000,
        maxScale: 0
    });
```


## 片段 2

```javascript
highwaysLayer.displayFilterInfo = {
    mode: "scale",
    filters: [
    {
        title: "Large highways",
        minScale: Infinity,
        maxScale: 150000,
        where: "highway IN ('motorway')"
    },
    {
        title: "Small highways",
        minScale: 150000,
        maxScale: 60000,
        where: "highway IN ('motorway', 'trunk', 'trunk_link')"
    },
    {
        title: "Major roads",
        minScale: 60000,
        maxScale: 45000,
        where: "highway IN ('motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'primary_link')"
    },
    {
        title: "Roads",
        minScale: 45000,
        maxScale: 30000,
        where: "highway IN ('motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'primary_link')"
    },
    {
        title: "Smallest roads",
        minScale: 30000,
        maxScale: 10000,
        where: "highway IN ('motorway', 'motorway_link', 'trunk', 'trunk_link', 'primary', 'primary_link', 'secondary', 'secondary_link')"
    },
    {
        title: "all",
        minScale: 10000,
        maxScale: 0
    }
    ]
 };
```

