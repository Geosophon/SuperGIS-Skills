# czml-spheres-and-ellipsoids

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/czml-spheres-and-ellipsoids/main.js`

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
    name: "CZML Geometries: Spheres and Ellipsoids",
    version: "1.0",
  },
  {
    id: "blueEllipsoid",
    name: "blue ellipsoid",
    position: {
      cartographicDegrees: [-114.0, 40.0, 300000.0],
    },
    ellipsoid: {
      radii: {
        cartesian: [200000.0, 200000.0, 300000.0],
      },
      fill: true,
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
    id: "redSphere",
    name: "Red sphere with black outline",
    position: {
      cartographicDegrees: [-107.0, 40.0, 300000.0],
    },
    ellipsoid: {
      radii: {
        cartesian: [300000.0, 300000.0, 300000.0],
      },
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
        rgbaf: [0, 0, 0, 1],
      },
    },
  },
  {
    id: "yellowEllipsoid",
    name: "ellipsoid with yellow outline",
    position: {
      cartographicDegrees: [-100.0, 40.0, 300000.0],
    },
    ellipsoid: {
      radii: {
        cartesian: [200000.0, 200000.0, 300000.0],
      },
      fill: false,
      outline: true,
      outlineColor: {
        rgba: [255, 255, 0, 255],
      },
      slicePartitions: 24,
      stackPartitions: 36,
    },
  },
];

const viewer = new Cesium.Viewer("cesiumContainer");
const dataSourcePromise = Cesium.CzmlDataSource.load(czml);
viewer.dataSources.add(dataSourcePromise);
viewer.zoomTo(dataSourcePromise);
```
