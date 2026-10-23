# gpx

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/gpx/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer", {
  terrain: Cesium.Terrain.fromWorldTerrain(),
});

const pinBuilder = new Cesium.PinBuilder();

Sandcastle.addToolbarMenu(
  [
    {
      text: "Track with Waypoints",
      onselect: function () {
        viewer.dataSources
          .add(
            Cesium.GpxDataSource.load("../../SampleData/gpx/lamina.gpx", {
              clampToGround: true,
            }),
          )
          .then(function (dataSource) {
            viewer.zoomTo(dataSource.entities);
          });
      },
    },
    {
      text: "Route",
      onselect: function () {
        viewer.dataSources
          .add(
            Cesium.GpxDataSource.load("../../SampleData/gpx/route.gpx", {
              clampToGround: true,
            }),
          )
          .then(function (dataSource) {
            viewer.zoomTo(dataSource.entities);
          });
      },
    },
    {
      text: "Waypoints",
      onselect: function () {
        viewer.dataSources
          .add(
            Cesium.GpxDataSource.load("../../SampleData/gpx/wpt.gpx", {
              clampToGround: true,
            }),
          )
          .then(function (dataSource) {
            viewer.zoomTo(dataSource.entities);
          });
      },
    },
    {
      text: "Multiple Tracks with Waypoints",
      onselect: function () {
        viewer.dataSources
          .add(
            Cesium.GpxDataSource.load("../../SampleData/gpx/complexTrk.gpx", {
              clampToGround: true,
            }),
          )
          .then(function (dataSource) {
            viewer.zoomTo(dataSource.entities);
          });
      },
    },
    {
      text: "Symbology Options",
      onselect: function () {
        viewer.dataSources
          .add(
            Cesium.GpxDataSource.load("../../SampleData/gpx/lamina.gpx", {
              clampToGround: true,
              trackColor: Cesium.Color.YELLOW,
              waypointImage: pinBuilder.fromMakiIconId(
                "bicycle",
                Cesium.Color.BLUE,
                48,
              ),
            }),
          )
          .then(function (dataSource) {
            viewer.zoomTo(dataSource.entities);
          });
      },
    },
  ],
  "toolbar",
);

Sandcastle.reset = function () {
  viewer.dataSources.removeAll();
  viewer.clock.clockRange = Cesium.ClockRange.UNBOUNDED;
  viewer.clock.clockStep = Cesium.ClockStep.SYSTEM_CLOCK;
};
```
