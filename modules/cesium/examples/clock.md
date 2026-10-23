# clock

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/clock/main.js`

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

// Create a clock that loops on Christmas day 2013 and runs in 4000x real time.
const clock = new Cesium.Clock({
  startTime: Cesium.JulianDate.fromIso8601("2013-12-25"),
  currentTime: Cesium.JulianDate.fromIso8601("2013-12-25"),
  stopTime: Cesium.JulianDate.fromIso8601("2013-12-26"),
  clockRange: Cesium.ClockRange.LOOP_STOP, // loop when we hit the end time
  clockStep: Cesium.ClockStep.SYSTEM_CLOCK_MULTIPLIER,
  multiplier: 4000, // how much time to advance each tick
  shouldAnimate: true, // Animation on by default
});

const viewer = new Cesium.Viewer("cesiumContainer", {
  clockViewModel: new Cesium.ClockViewModel(clock),
});

viewer.scene.globe.enableLighting = true;

Sandcastle.addToolbarButton("Reset Current Time", function () {
  const resetTime = viewer.clockViewModel.startTime;
  viewer.clockViewModel.currentTime = resetTime;
  viewer.timeline.updateFromClock();
});

Sandcastle.addToolbarButton("Slow Down Clock", function () {
  viewer.clockViewModel.multiplier /= 2;
});

Sandcastle.addToolbarButton("Speed Up Clock", function () {
  viewer.clockViewModel.multiplier *= 2;
});
```
