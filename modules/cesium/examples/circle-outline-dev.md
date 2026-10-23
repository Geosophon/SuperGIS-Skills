# circle-outline-dev

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/circle-outline-dev/main.js`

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

// Example 1: Draw a circle outline on the globe surface.
// Create the circle outline geometry.
let circleOutlineGeometry = new Cesium.CircleOutlineGeometry({
  center: Cesium.Cartesian3.fromDegrees(-100.0, 40.0),
  radius: 200000.0,
});
// Create a geometry instance using the circle outline
// created above.
let circleOutlineInstance = new Cesium.GeometryInstance({
  geometry: circleOutlineGeometry,
  attributes: {
    color: Cesium.ColorGeometryInstanceAttribute.fromColor(Cesium.Color.WHITE),
  },
});
// Add the geometry instance to primitives.
scene.primitives.add(
  new Cesium.Primitive({
    geometryInstances: circleOutlineInstance,
    appearance: new Cesium.PerInstanceColorAppearance({
      flat: true,
      renderState: {
        lineWidth: Math.min(2.0, scene.maximumAliasedLineWidth),
      },
    }),
  }),
);

// Example 2: Draw a green extruded circle.
// Create the circle outline geometry.  To extrude, specify
// the height of the geometry with the extrudedHeight option.
// The numberOfVerticalLines option is used to determine
// how many lines connect the top and bottom of the circle.
circleOutlineGeometry = new Cesium.CircleOutlineGeometry({
  center: Cesium.Cartesian3.fromDegrees(-95.0, 40.0),
  radius: 100000.0,
  extrudedHeight: 200000.0,
  numberOfVerticalLines: 16,
});
// Create a geometry instance using the circle outline
// created above.
circleOutlineInstance = new Cesium.GeometryInstance({
  geometry: circleOutlineGeometry,
  attributes: {
    color: Cesium.ColorGeometryInstanceAttribute.fromColor(Cesium.Color.WHITE),
  },
});
// Add the geometry instance to primitives.
scene.primitives.add(
  new Cesium.Primitive({
    geometryInstances: circleOutlineInstance,
    appearance: new Cesium.PerInstanceColorAppearance({
      flat: true,
      renderState: {
        lineWidth: Math.min(2.0, scene.maximumAliasedLineWidth),
      },
    }),
  }),
);
```
