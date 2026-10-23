# czml-wall

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/czml-wall/main.js`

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
    name: "CZML Wall",
    version: "1.0",
  },
  {
    id: "wall",
    wall: {
      positions: {
        cartographicDegrees: [
          -115.0, 50.0, 1500000, -112.5, 50.0, 500000, -110.0, 50.0, 1500000,
          -107.5, 50.0, 500000, -105.0, 50.0, 1500000, -102.5, 50.0, 500000,
          -100.0, 50.0, 1500000, -97.5, 50.0, 500000, -95.0, 50.0, 1500000,
          -92.5, 50.0, 500000, -90.0, 50.0, 1500000,
        ],
      },
      material: {
        solidColor: {
          color: {
            rgba: [255, 0, 0, 150],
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
