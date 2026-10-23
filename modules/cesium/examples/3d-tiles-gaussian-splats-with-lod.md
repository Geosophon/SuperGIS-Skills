# 3d-tiles-gaussian-splats-with-lod

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/3d-tiles-gaussian-splats-with-lod/main.js`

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
import Sandcastle from "Sandcastle";

const viewer = new Cesium.Viewer("cesiumContainer", {
  terrain: Cesium.Terrain.fromWorldTerrain(),
  timeline: false,
  animation: false,
  baseLayerPicker: false,
  sceneModePicker: false,
});

const center = Cesium.Cartesian3.fromDegrees(
  -122.13810992689156,
  47.644519699638366,
  120,
);
const boundingSphere = new Cesium.BoundingSphere(center, 50.0);
const offset = new Cesium.HeadingPitchRange(
  Cesium.Math.toRadians(100.0),
  Cesium.Math.toRadians(-25.0),
  500.0,
);
viewer.camera.viewBoundingSphere(boundingSphere, offset);

try {
  const tileset = await Cesium.Cesium3DTileset.fromIonAssetId(4547222);
  viewer.scene.primitives.add(tileset);
} catch (error) {
  console.log(`Error loading tileset: ${error}`);
}

Sandcastle.addToolbarButton("Next view →", function () {
  // Increment the camera offset parameters and fly to the new angle
  offset.heading -= 100;
  offset.pitch = Cesium.Math.toRadians(-25.0);
  offset.range -= 100;

  if (offset.range <= 0) {
    offset.range = 500;
  }

  viewer.camera.flyToBoundingSphere(boundingSphere, { offset });
});
```
