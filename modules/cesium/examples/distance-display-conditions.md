# distance-display-conditions

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/distance-display-conditions/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer");

function addBillboardAndRectangle() {
  Sandcastle.declare(addBillboardAndRectangle);

  viewer.entities.add({
    position: Cesium.Cartesian3.fromDegrees(-77, 40.5),
    billboard: {
      image: "../images/facility.gif",
      distanceDisplayCondition: new Cesium.DistanceDisplayCondition(5.5e6),
    },
    rectangle: {
      coordinates: Cesium.Rectangle.fromDegrees(-80.5, 39.7, -75.1, 42.0),
      height: 0.0,
      material: Cesium.Color.RED.withAlpha(0.5),
      outline: true,
      outlineColor: Cesium.Color.RED,
      distanceDisplayCondition: new Cesium.DistanceDisplayCondition(0.0, 5.5e6),
    },
  });
}

function addPointAndModel() {
  Sandcastle.declare(addPointAndModel);

  const position = Cesium.Cartesian3.fromDegrees(-75.59777, 40.03883, 0.0);
  const heading = Cesium.Math.toRadians(135);
  const hpr = new Cesium.HeadingPitchRoll(heading, 0.0, 0.0);
  const orientation = Cesium.Transforms.headingPitchRollQuaternion(
    position,
    hpr,
  );

  viewer.entities.add({
    position: position,
    orientation: orientation,
    point: {
      pixelSize: 10,
      color: Cesium.Color.YELLOW,
      distanceDisplayCondition: new Cesium.DistanceDisplayCondition(250.5),
    },
    model: {
      uri: "../../SampleData/models/GroundVehicle/GroundVehicle.glb",
      distanceDisplayCondition: new Cesium.DistanceDisplayCondition(0.0, 250.5),
    },
  });
}

Sandcastle.addToolbarMenu([
  {
    text: "Billboard and Primitive",
    onselect: function () {
      addBillboardAndRectangle();
      Sandcastle.highlight(addBillboardAndRectangle);
    },
  },
  {
    text: "Point and Model",
    onselect: function () {
      addPointAndModel();
      Sandcastle.highlight(addPointAndModel);
    },
  },
]);

Sandcastle.reset = function () {
  viewer.camera.flyHome(0);
  viewer.entities.removeAll();
};
```
