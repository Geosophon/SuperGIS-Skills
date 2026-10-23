# z-indexing-geometry

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/z-indexing-geometry/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer");

viewer.entities.add({
  id: "Red rectangle, zIndex 1",
  rectangle: {
    coordinates: Cesium.Rectangle.fromDegrees(-110.0, 20.0, -100.5, 30.0),
    material: Cesium.Color.RED,
    zIndex: 1,
  },
});

viewer.entities.add({
  id: "Textured rectangle, zIndex 2",
  rectangle: {
    coordinates: Cesium.Rectangle.fromDegrees(-112.0, 25.0, -102.5, 35.0),
    material: "../images/Cesium_Logo_Color.jpg",
    zIndex: 2,
  },
});

viewer.entities.add({
  id: "Blue rectangle, zIndex 3",
  rectangle: {
    coordinates: Cesium.Rectangle.fromDegrees(-110.0, 31.0, -100.5, 41.0),
    material: Cesium.Color.BLUE,
    zIndex: 3,
  },
});

viewer.entities.add({
  id: "Textured rectangle, zIndex 3",
  rectangle: {
    coordinates: Cesium.Rectangle.fromDegrees(-99.5, 20.0, -90.0, 30.0),
    material: "../images/Cesium_Logo_Color.jpg",
    zIndex: 3,
  },
});

viewer.entities.add({
  id: "Green rectangle, zIndex 2",
  rectangle: {
    coordinates: Cesium.Rectangle.fromDegrees(-97.5, 25.0, -88.0, 35.0),
    material: Cesium.Color.GREEN,
    zIndex: 2,
  },
});

viewer.entities.add({
  id: "Blue rectangle, zIndex 1",
  rectangle: {
    coordinates: Cesium.Rectangle.fromDegrees(-99.5, 31.0, -90.0, 41.0),
    material: Cesium.Color.BLUE,
    zIndex: 1,
  },
});

if (!Cesium.Entity.supportsPolylinesOnTerrain(viewer.scene)) {
  window.alert(
    "Polylines on terrain are not supported on this platform, Z-index will be ignored",
  );
}

if (!Cesium.Entity.supportsMaterialsforEntitiesOnTerrain(viewer.scene)) {
  window.alert(
    "Textured materials on terrain polygons are not supported on this platform, Z-index will be ignored",
  );
}

viewer.entities.add({
  id: "Polyline, zIndex 2",
  polyline: {
    positions: Cesium.Cartesian3.fromDegreesArray([-120.0, 22.0, -80.0, 22.0]),
    width: 8.0,
    material: new Cesium.PolylineGlowMaterialProperty({
      glowPower: 0.2,
      color: Cesium.Color.BLUE,
    }),
    zIndex: 2,
    clampToGround: true,
  },
});

viewer.zoomTo(viewer.entities);
```
