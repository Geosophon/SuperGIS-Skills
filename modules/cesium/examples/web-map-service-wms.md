# web-map-service-wms

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/web-map-service-wms/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer");

// Add a WMS imagery layer
const layer = new Cesium.ImageryLayer(
  new Cesium.WebMapServiceImageryProvider({
    url: "https://services.ga.gov.au/gis/services/2022OffshorePetroleumAcreageReleaseAreas/MapServer/WMSServer",
    layers: "2022OffshorePetroleumAcreageReleaseAreas",
    parameters: {
      transparent: true,
      format: "image/png",
    },
  }),
);
viewer.imageryLayers.add(layer);

// Start off looking at Australia.
viewer.camera.setView({
  destination: Cesium.Rectangle.fromDegrees(114.591, -45.837, 148.97, -5.73),
});
```
