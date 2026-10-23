# clamp-to-3d-model

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/clamp-to-3d-model/main.js`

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
// @ts-nocheck

import * as Cesium from "cesium";

const viewer = new Cesium.Viewer("cesiumContainer", {
  infoBox: false,
  selectionIndicator: false,
  shadows: true,
  shouldAnimate: true,
});
const scene = viewer.scene;
scene.globe.depthTestAgainstTerrain = true;

if (!scene.sampleHeightSupported) {
  window.alert("This browser does not support sampleHeight.");
}

const longitude = -2.1480545852753163;
const latitude = 0.7688240036937101;
const range = 0.000001;
const duration = 4.0;

const entity = viewer.entities.add({
  position: Cesium.Cartesian3.fromRadians(longitude, latitude),
  model: {
    uri: "../../SampleData/models/GroundVehicle/GroundVehicle.glb",
  },
});

const point = viewer.entities.add({
  position: new Cesium.CallbackProperty(updatePosition, false),
  point: {
    pixelSize: 10,
    color: Cesium.Color.YELLOW,
    disableDepthTestDistance: Number.POSITIVE_INFINITY,
  },
  label: {
    show: false,
    showBackground: true,
    font: "14px monospace",
    horizontalOrigin: Cesium.HorizontalOrigin.LEFT,
    verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
    pixelOffset: new Cesium.Cartesian2(5, 5),
    disableDepthTestDistance: Number.POSITIVE_INFINITY,
  },
});

const objectsToExclude = [point];
const cartographic = new Cesium.Cartographic();

function updatePosition(time, result) {
  const offset = (time.secondsOfDay % duration) / duration;
  cartographic.longitude = longitude - range + offset * range * 2.0;
  cartographic.latitude = latitude;

  let height;
  if (scene.sampleHeightSupported) {
    height = scene.sampleHeight(cartographic, objectsToExclude);
  }

  if (Cesium.defined(height)) {
    cartographic.height = height;
    point.label.text = `${Math.abs(height).toFixed(2).toString()} m`;
    point.label.show = true;
  } else {
    cartographic.height = 0.0;
    point.label.show = false;
  }

  return Cesium.Cartographic.toCartesian(
    cartographic,
    Cesium.Ellipsoid.WGS84,
    result,
  );
}
viewer.trackedEntity = entity;
```
