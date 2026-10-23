# map-pins

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/map-pins/main.js`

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
  timeline: false,
  animation: false,
});

const pinBuilder = new Cesium.PinBuilder();

const bluePin = viewer.entities.add({
  name: "Blank blue pin",
  position: Cesium.Cartesian3.fromDegrees(-75.170726, 39.9208667),
  billboard: {
    image: pinBuilder.fromColor(Cesium.Color.ROYALBLUE, 48).toDataURL(),
    verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
  },
});

const questionPin = viewer.entities.add({
  name: "Question mark",
  position: Cesium.Cartesian3.fromDegrees(-75.1698529, 39.9220071),
  billboard: {
    image: pinBuilder.fromText("?", Cesium.Color.BLACK, 48).toDataURL(),
    verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
  },
});

const url = Cesium.buildModuleUrl("Assets/Textures/maki/grocery.png");
const groceryPin = Promise.resolve(
  pinBuilder.fromUrl(url, Cesium.Color.GREEN, 48),
).then(function (canvas) {
  return viewer.entities.add({
    name: "Grocery store",
    position: Cesium.Cartesian3.fromDegrees(-75.1705217, 39.921786),
    billboard: {
      image: canvas.toDataURL(),
      verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
    },
  });
});

//Create a red pin representing a hospital from the maki icon set.
const hospitalPin = Promise.resolve(
  pinBuilder.fromMakiIconId("hospital", Cesium.Color.RED, 48),
).then(function (canvas) {
  return viewer.entities.add({
    name: "Hospital",
    position: Cesium.Cartesian3.fromDegrees(-75.1698606, 39.9211275),
    billboard: {
      image: canvas.toDataURL(),
      verticalOrigin: Cesium.VerticalOrigin.BOTTOM,
    },
  });
});

//Since some of the pins are created asynchronously, wait for them all to load before zooming/
Promise.all([bluePin, questionPin, groceryPin, hospitalPin]).then(
  function (pins) {
    viewer.zoomTo(pins);
  },
);
```
