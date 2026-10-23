# 4.32 的发行说明

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/release-notes/`

## 片段 1

```javascript
import type { GeometryUnion } from "@geoscene/core/unionTypes.js".

    const geometries: GeometryUnion[] = [polygon1, extent1, point1];
    const union = unionOperator.executeMany(geometries);
```


## 片段 2

```javascript
const geometries: GeometryUnion[] = [polygon1, extent1, point1];
    for (const geometry of geometries) {
    switch (geometry.type) {
        case "polygon":
        // Typescript correctly infers the geometry type is a polygon
        const firstRing = geometry.rings.at(0);
        // work with first ring
        break;
        default:
        // Handle the rest
    }
}
```


## 片段 3

```javascript
let citiesLayer = new FeatureLayer({
 url: "http://url.to.service",
});

// At 4.32 this works in TypeScript
citiesLayer.renderer = {
    type: "simple",
    symbol: {
        type: "simple-marker",
        size: 6,
        color: "black",
        outline: {
            width: 0.5,
            color: "white"
        }
    }
};
```

