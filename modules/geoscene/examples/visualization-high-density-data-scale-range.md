# 可见比例范围

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/high-density-data/scale-range/`

## 片段 1

```javascript
const url = "https://services.arcgis.com/P3ePLMYs2RVChkJx/ArcGIS/rest/services/ACS_Vehicle_Availability_Boundaries/FeatureServer";

    const statesLayer = new FeatureLayer({
        url,
        layerId: 0,
        minScale: 0,
        maxScale: 30000001,
        effect
    });
    const countiesLayer = new FeatureLayer({
        url,
        layerId: 1,
        minScale: 30000000,
        maxScale: 2000001,
        effect
    });
    const tractsLayer = new FeatureLayer({
        url,
        layerId: 2,
        // This prevents the app from loading all census tracts at small scales
        minScale: 2000000,
        maxScale: 0,
        effect
    });
```

