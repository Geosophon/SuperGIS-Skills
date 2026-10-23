# czml-zindex

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/czml-zindex/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);
</style>
<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar"></div>
```

## 脚本

```js
import * as Cesium from "cesium";

const czml = [
  {
    id: "document",
    name: "CZML zIndex",
    version: "1.0",
  },
  {
    id: "shape1",
    name: "Blue circle",
    position: {
      cartographicDegrees: [-105.0, 40.0, 0.0],
    },
    ellipse: {
      semiMinorAxis: 300000.0,
      semiMajorAxis: 300000.0,
      zIndex: 3,
      material: {
        solidColor: {
          color: {
            rgba: [0, 0, 255, 255],
          },
        },
      },
    },
  },
  {
    id: "shape2",
    name: "Green corridor",
    corridor: {
      positions: {
        cartographicDegrees: [-90.0, 43.0, 0, -95.0, 43.0, 0, -95.0, 38.0, 0],
      },
      width: 200000.0,
      zIndex: 3,
      material: {
        solidColor: {
          color: {
            rgba: [0, 255, 0, 255],
          },
        },
      },
    },
  },
  {
    id: "shape3",
    name: "Red polygon",
    polygon: {
      positions: {
        cartographicDegrees: [
          -115.0, 47.0, 0, -115.0, 42.0, 0, -107.0, 43.0, 0, -102.0, 41.0, 0,
          -102.0, 45.0, 0,
        ],
      },
      zIndex: 1,
      material: {
        solidColor: {
          color: {
            rgba: [255, 0, 0, 255],
          },
        },
      },
    },
  },
  {
    id: "shape4",
    name: "Striped rectangle",
    rectangle: {
      coordinates: {
        wsenDegrees: [-105, 40, -95, 50],
      },
      zIndex: 2,
      fill: true,
      material: {
        stripe: {
          orientation: "VERTICAL",
          evenColor: { rgba: [255, 255, 0, 255] },
          oddColor: { rgba: [255, 0, 255, 255] },
          repeat: 5,
        },
      },
    },
  },
];

const viewer = new Cesium.Viewer("cesiumContainer");
const dataSourcePromise = Cesium.CzmlDataSource.load(czml);
viewer.dataSources.add(dataSourcePromise);
viewer.zoomTo(dataSourcePromise);
```
