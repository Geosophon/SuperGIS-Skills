# time-dynamic-point-cloud

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/time-dynamic-point-cloud/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer", {
  shouldAnimate: true,
});

const dates = [
  "2018-07-19T15:18:00Z",
  "2018-07-19T15:18:00.5Z",
  "2018-07-19T15:18:01Z",
  "2018-07-19T15:18:01.5Z",
  "2018-07-19T15:18:02Z",
  "2018-07-19T15:18:02.5Z",
];

const uris = [
  "../../SampleData/Cesium3DTiles/PointCloud/PointCloudTimeDynamic/0.pnts",
  "../../SampleData/Cesium3DTiles/PointCloud/PointCloudTimeDynamic/1.pnts",
  "../../SampleData/Cesium3DTiles/PointCloud/PointCloudTimeDynamic/2.pnts",
  "../../SampleData/Cesium3DTiles/PointCloud/PointCloudTimeDynamic/3.pnts",
  "../../SampleData/Cesium3DTiles/PointCloud/PointCloudTimeDynamic/4.pnts",
];

function dataCallback(interval, index) {
  return {
    uri: uris[index],
  };
}

const timeIntervalCollection =
  Cesium.TimeIntervalCollection.fromIso8601DateArray({
    iso8601Dates: dates,
    dataCallback: dataCallback,
  });

const pointCloud = new Cesium.TimeDynamicPointCloud({
  intervals: timeIntervalCollection,
  clock: viewer.clock,
  style: new Cesium.Cesium3DTileStyle({
    pointSize: 5,
  }),
});
viewer.scene.primitives.add(pointCloud);

const start = Cesium.JulianDate.fromIso8601(dates[0]);
const stop = Cesium.JulianDate.fromIso8601(dates[dates.length - 1]);

viewer.timeline.zoomTo(start, stop);

const clock = viewer.clock;
clock.startTime = start;
clock.currentTime = start;
clock.stopTime = stop;
clock.clockRange = Cesium.ClockRange.LOOP_STOP;

viewer.zoomTo(pointCloud, new Cesium.HeadingPitchRange(0.0, -0.5, 50.0));
```
