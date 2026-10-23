# projection

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/projection/main.js`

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

// Click the projection picker to switch between orthographic and perspective projections.
const viewer = new Cesium.Viewer("cesiumContainer", {
  projectionPicker: true,
});

// start with orthographic projection
viewer.projectionPicker.viewModel.switchToOrthographic();

const position = Cesium.Cartesian3.fromDegrees(-123.0744619, 44.0503706, 0.0);
const hpr = new Cesium.HeadingPitchRoll(Cesium.Math.toRadians(135), 0.0, 0.0);
const orientation = Cesium.Transforms.headingPitchRollQuaternion(position, hpr);

const entity = viewer.entities.add({
  position: position,
  orientation: orientation,
  model: {
    uri: "../../SampleData/models/CesiumMilkTruck/CesiumMilkTruck.glb",
    minimumPixelSize: 128,
    maximumScale: 20000,
  },
});
viewer.trackedEntity = entity;
```
