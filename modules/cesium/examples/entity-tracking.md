# entity-tracking

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/entity-tracking/main.js`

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

// This example illustrates the possible tracking reference frames
// apllied to two different entities: a near surface slow moving
// object and a satellite
const viewer = new Cesium.Viewer("cesiumContainer", {
  terrain: Cesium.Terrain.fromWorldTerrain(),
  shouldAnimate: true,
});

const startTime = Cesium.JulianDate.fromIso8601("2012-03-15T10:00:00Z");

const satelliteStopTime = Cesium.JulianDate.fromIso8601("2012-03-16T10:00:00Z");

const droneStopTime = Cesium.JulianDate.fromIso8601("2012-03-15T10:00:30Z");

const dataSource = await viewer.dataSources.add(
  Cesium.CzmlDataSource.load("../../SampleData/tracking.czml"),
);

const satellite = dataSource.entities.getById("Satellite/ISS");
const drone = dataSource.entities.getById("CesiumDrone");

satellite.viewFrom = new Cesium.Cartesian3(-300, 20, 100);
drone.viewFrom = new Cesium.Cartesian3(-50, 0, 5);

Sandcastle.addDefaultToolbarButton("Satellites", function () {
  viewer.clock.stopTime = satelliteStopTime;
  viewer.clock.currentTime = startTime;
  viewer.clock.multiplier = 30;
  viewer.timeline.zoomTo(startTime, satelliteStopTime);
  viewer.trackedEntity = satellite;
});

Sandcastle.addToolbarButton("Drone", function () {
  viewer.clock.stopTime = droneStopTime;
  viewer.clock.currentTime = startTime;
  viewer.clock.multiplier = 1;
  viewer.timeline.zoomTo(startTime, droneStopTime);
  viewer.trackedEntity = drone;
});

Sandcastle.addToolbarMenu([
  {
    text: "Tracking reference frame: Auto-detect",
    onselect: function () {
      satellite.trackingReferenceFrame =
        Cesium.TrackingReferenceFrame.AUTODETECT;
      drone.trackingReferenceFrame = Cesium.TrackingReferenceFrame.AUTODETECT;
    },
  },
  {
    text: "Tracking reference frame: Inertial",
    onselect: function () {
      satellite.trackingReferenceFrame = Cesium.TrackingReferenceFrame.INERTIAL;
      drone.trackingReferenceFrame = Cesium.TrackingReferenceFrame.INERTIAL;
    },
  },
  {
    text: "Tracking reference frame: Velocity",
    onselect: function () {
      satellite.trackingReferenceFrame = Cesium.TrackingReferenceFrame.VELOCITY;
      drone.trackingReferenceFrame = Cesium.TrackingReferenceFrame.VELOCITY;
    },
  },
  {
    text: "Tracking reference frame: East-North-Up",
    onselect: function () {
      satellite.trackingReferenceFrame = Cesium.TrackingReferenceFrame.ENU;
      drone.trackingReferenceFrame = Cesium.TrackingReferenceFrame.ENU;
    },
  },
]);
```
