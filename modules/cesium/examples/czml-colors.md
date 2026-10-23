# czml-colors

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/czml-colors/main.js`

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
    name: "CZML Colors",
    version: "1.0",
  },
  {
    id: "rgba",
    name: "Rectangle with outline using RGBA Colors",
    rectangle: {
      coordinates: {
        wsenDegrees: [-120, 40, -110, 50],
      },
      fill: true,
      material: {
        solidColor: {
          color: {
            rgba: [255, 0, 0, 100],
          },
        },
      },
      height: 0, // disables ground clamping, needed for outlines
      outline: true,
      outlineColor: {
        rgba: [0, 0, 0, 255],
      },
    },
  },
  {
    id: "rgbaf",
    name: "Rectangle using RGBAF Colors",
    rectangle: {
      coordinates: { wsenDegrees: [-100, 40, -90, 50] },
      fill: true,
      material: {
        solidColor: {
          color: {
            rgbaf: [1, 0, 0, 0.39],
          },
        },
      },
      height: 0, // disables ground clamping, needed for outlines
      outline: true,
      outlineColor: {
        rgba: [0, 0, 0, 255],
      },
    },
  },
];

const viewer = new Cesium.Viewer("cesiumContainer");
const dataSourcePromise = Cesium.CzmlDataSource.load(czml);
viewer.dataSources.add(dataSourcePromise);
viewer.zoomTo(dataSourcePromise);
```
