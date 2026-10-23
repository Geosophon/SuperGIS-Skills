# volumes-dev

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/volumes-dev/main.js`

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
import Sandcastle from "Sandcastle";

function createPrimitives(scene) {
  const e = scene.primitives.add(
    new Cesium.EllipsoidPrimitive({
      center: Cesium.Cartesian3.fromDegrees(-75.0, 40.0, 500000.0),
      radii: new Cesium.Cartesian3(500000.0, 500000.0, 500000.0),
      material: Cesium.Material.fromType(Cesium.Material.RimLightingType),
    }),
  );
  Sandcastle.declare(e); // For Sandcastle highlighting.

  const e2 = scene.primitives.add(
    new Cesium.EllipsoidPrimitive({
      modelMatrix: Cesium.Transforms.eastNorthUpToFixedFrame(
        Cesium.Cartesian3.fromDegrees(-95.0, 40.0, 500000.0),
      ),
      radii: new Cesium.Cartesian3(300000.0, 300000.0, 500000.0),
      material: Cesium.Material.fromType(Cesium.Material.StripeType),
    }),
  );
  Sandcastle.declare(e2); // For Sandcastle highlighting.
}

const viewer = new Cesium.Viewer("cesiumContainer");
viewer.screenSpaceEventHandler.setInputAction(function (movement) {
  const pickedPrimitive = viewer.scene.pick(movement.endPosition);
  Sandcastle.highlight(pickedPrimitive);
}, Cesium.ScreenSpaceEventType.MOUSE_MOVE);

createPrimitives(viewer.scene);
```
