# 光晕

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/high-density-data/bloom/`

## 片段 1

```javascript
const earthquakesLayer = new FeatureLayer({
        url: "https://services.arcgis.com/6DIQcwlPy8knb6sg/arcgis/rest/services/quakes/FeatureServer/0/",
        renderer: {
            type: "simple",
            symbol: {
                type: "simple-marker",
                color: "#fd7f6f",
                size: 1,
                outline: null
            }
        }
    });

 earthquakesLayer.effect = "bloom(1.3, 0.1px, 15%)";
```


## 片段 2

```javascript
const highwaysLayer = new FeatureLayer({
        url: "https://services1.arcgis.com/O1JpcwDW8sjYuddV/arcgis/rest/services/Annual_Average_Daily_Traffic_TDA/FeatureServer",
        effect: "bloom(1, 0px, 1%)"
    });
```

