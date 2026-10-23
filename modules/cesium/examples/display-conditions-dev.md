# display-conditions-dev

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/display-conditions-dev/main.js`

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
const scene = viewer.scene;

function addBillboardAndPrimitive() {
  Sandcastle.declare(addBillboardAndPrimitive);

  const billboards = scene.primitives.add(new Cesium.BillboardCollection());
  billboards.add({
    image: "../images/facility.gif",
    position: Cesium.Cartesian3.fromDegrees(-77, 40.5),
    distanceDisplayCondition: new Cesium.DistanceDisplayCondition(5.5e6),
  });

  scene.primitives.add(
    new Cesium.Primitive({
      geometryInstances: new Cesium.GeometryInstance({
        geometry: new Cesium.RectangleGeometry({
          rectangle: Cesium.Rectangle.fromDegrees(-80.5, 39.7, -75.1, 42.0),
          vertexFormat: Cesium.PerInstanceColorAppearance.VERTEX_FORMAT,
        }),
        attributes: {
          color: Cesium.ColorGeometryInstanceAttribute.fromColor(
            new Cesium.Color(1.0, 0.0, 0.0, 0.5),
          ),
          distanceDisplayCondition:
            new Cesium.DistanceDisplayConditionGeometryInstanceAttribute(
              0.0,
              5.5e6,
            ),
        },
      }),
      appearance: new Cesium.PerInstanceColorAppearance({
        closed: true,
      }),
    }),
  );
}

async function addPointAndModel() {
  Sandcastle.declare(addPointAndModel);

  const position = Cesium.Cartesian3.fromDegrees(-75.59777, 40.03883);

  const pointPrimitives = scene.primitives.add(
    new Cesium.PointPrimitiveCollection(),
  );
  pointPrimitives.add({
    color: Cesium.Color.YELLOW,
    position: position,
    distanceDisplayCondition: new Cesium.DistanceDisplayCondition(250.5),
  });

  try {
    scene.primitives.add(
      await Cesium.Model.fromGltfAsync({
        url: "../../SampleData/models/GroundVehicle/GroundVehicle.glb",
        modelMatrix: Cesium.Transforms.eastNorthUpToFixedFrame(position),
        distanceDisplayCondition: new Cesium.DistanceDisplayCondition(
          0.0,
          250.5,
        ),
      }),
    );
  } catch (error) {
    window.alert(error);
  }
}

Sandcastle.addToolbarMenu([
  {
    text: "Billboard and Primitive",
    onselect: function () {
      addBillboardAndPrimitive();
      Sandcastle.highlight(addBillboardAndPrimitive);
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
  scene.primitives.removeAll();
};
```
