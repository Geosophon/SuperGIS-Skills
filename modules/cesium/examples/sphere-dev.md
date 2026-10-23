# sphere-dev

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/sphere-dev/main.js`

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

// Draw a red sphere and position it on the globe surface.

const radius = 300000.0;
// Sphere geometries are initially centered on the origin.
// We can use a model matrix to position the sphere on the
// globe surface.
const positionOnEllipsoid = Cesium.Cartesian3.fromDegrees(-100.0, 40.0);
const modelMatrix = Cesium.Matrix4.multiplyByTranslation(
  Cesium.Transforms.eastNorthUpToFixedFrame(positionOnEllipsoid),
  new Cesium.Cartesian3(0.0, 0.0, radius),
  new Cesium.Matrix4(),
);
// Create a sphere geometry.
const sphereGeometry = new Cesium.SphereGeometry({
  vertexFormat: Cesium.PerInstanceColorAppearance.VERTEX_FORMAT,
  radius: radius,
});
// Create a geometry instance using the geometry
// and model matrix created above.
const sphereInstance = new Cesium.GeometryInstance({
  geometry: sphereGeometry,
  modelMatrix: modelMatrix,
  attributes: {
    color: Cesium.ColorGeometryInstanceAttribute.fromColor(Cesium.Color.RED),
  },
});
// Add the sphere instance to primitives
scene.primitives.add(
  new Cesium.Primitive({
    geometryInstances: sphereInstance,
    appearance: new Cesium.PerInstanceColorAppearance({
      translucent: false,
      closed: true,
    }),
  }),
);
```
