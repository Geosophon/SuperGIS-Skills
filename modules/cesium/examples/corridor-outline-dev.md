# corridor-outline-dev

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/corridor-outline-dev/main.js`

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

// Create the viewer.
const viewer = new Cesium.Viewer("cesiumContainer");
const scene = viewer.scene;

// Example 1: Draw the outline of a corridor on the globe surface.
// Create the corridor outline geometry.
let corridorOutlineGeometry = new Cesium.CorridorOutlineGeometry({
  positions: Cesium.Cartesian3.fromDegreesArray([
    -100.0, 40.0, -105.0, 40.0, -105.0, 35.0,
  ]),
  width: 200000.0,
});
// Create the geometry instance.
const corridorOutline = new Cesium.GeometryInstance({
  geometry: corridorOutlineGeometry,
  attributes: {
    color: Cesium.ColorGeometryInstanceAttribute.fromColor(Cesium.Color.WHITE),
  },
});

// Example 2: Draw the outline of an extruded corridor.
// Create the corridor geometry.  To extrude, specify the
// height of the geometry with the extrudedHeight option.
corridorOutlineGeometry = new Cesium.CorridorOutlineGeometry({
  positions: Cesium.Cartesian3.fromDegreesArray([
    -90.0, 40.0, -95.0, 40.0, -95.0, 35.0,
  ]),
  width: 200000.0,
  cornerType: Cesium.CornerType.MITERED,
  extrudedHeight: 100000.0,
});
// Create the geometry instance.
const extrudedCorridorOutline = new Cesium.GeometryInstance({
  geometry: corridorOutlineGeometry,
  attributes: {
    color: Cesium.ColorGeometryInstanceAttribute.fromColor(Cesium.Color.WHITE),
  },
});

// Add both corridor outline instances to primitives
scene.primitives.add(
  new Cesium.Primitive({
    geometryInstances: [corridorOutline, extrudedCorridorOutline],
    appearance: new Cesium.PerInstanceColorAppearance({
      flat: true,
      renderState: {
        lineWidth: Math.min(2.0, scene.maximumAliasedLineWidth),
      },
    }),
  }),
);
```
