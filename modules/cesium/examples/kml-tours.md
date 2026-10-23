# kml-tours

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/kml-tours/main.js`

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
const options = {
  camera: viewer.scene.camera,
  canvas: viewer.scene.canvas,
};

let tour = null;
viewer.dataSources
  .add(
    Cesium.KmlDataSource.load(
      "../../SampleData/kml/eiffel-tower-flyto.kml",
      options,
    ),
  )
  .then(
    /** @param {Cesium.KmlDataSource} dataSource */
    function (dataSource) {
      tour = dataSource.kmlTours[0];
      tour.tourStart.addEventListener(function () {
        console.log("Start tour");
      });
      tour.tourEnd.addEventListener(function (terminated) {
        console.log(`${terminated ? "Terminate" : "End"} tour`);
      });
      tour.entryStart.addEventListener(function (entry) {
        console.log(`Play ${entry.type} (${entry.duration})`);
      });
      tour.entryEnd.addEventListener(function (entry, terminated) {
        console.log(`${terminated ? "Terminate" : "End"} ${entry.type}`);
      });
    },
  );

Sandcastle.addToolbarButton("Play", function () {
  tour.play(viewer.cesiumWidget);
});

Sandcastle.addToolbarButton("Terminate", function () {
  tour.stop();
});

Sandcastle.reset = function () {
  viewer.dataSources.removeAll();
  viewer.clock.clockRange = Cesium.ClockRange.UNBOUNDED;
  viewer.clock.clockStep = Cesium.ClockStep.SYSTEM_CLOCK;
};
```
