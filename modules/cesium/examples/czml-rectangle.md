# czml-rectangle

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/czml-rectangle/main.js`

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
    name: "CZML Geometries: Rectangle",
    version: "1.0",
  },
  {
    id: "redRectangle",
    name: "extruded red rectangle with black outline",
    rectangle: {
      coordinates: {
        wsenDegrees: [-120, 40, -110, 50],
      },
      height: 600000,
      extrudedHeight: 0,
      fill: true,
      material: {
        solidColor: {
          color: {
            rgba: [255, 0, 0, 100],
          },
        },
      },
      outline: true,
      outlineColor: {
        rgba: [0, 0, 0, 255],
      },
    },
  },
  {
    id: "stripeRectangle",
    name: "rectangle with blue/green stripes",
    rectangle: {
      coordinates: {
        wsenDegrees: [-105, 40, -95, 50],
      },
      height: 0,
      fill: true,
      material: {
        stripe: {
          orientation: "VERTICAL",
          evenColor: { rgba: [0, 255, 0, 255] },
          oddColor: { rgba: [0, 0, 255, 255] },
          repeat: 5,
        },
      },
    },
  },
  {
    id: "yellowRectangle",
    name: "extruded rectangle with yellow outline",
    rectangle: {
      coordinates: {
        wsenDegrees: [-90, 40, -80, 50],
      },
      height: 600000,
      extrudedHeight: 0,
      fill: false,
      outline: true,
      outlineColor: {
        rgba: [255, 255, 0, 255],
      },
      outlineWidth: 2,
      rotation: 0.5,
    },
  },
  {
    id: "textureRectangle",
    name: "rectangle with image, above surface",
    rectangle: {
      coordinates: {
        wsenDegrees: [-75, 40, -50, 45],
      },
      height: 600000,
      fill: true,
      material: {
        image: {
          image: { uri: "../images/Cesium_Logo_Color.jpg" },
          color: {
            rgba: [255, 255, 255, 128],
          },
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
