# drape-imagery-on-3d-tiles

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/drape-imagery-on-3d-tiles/main.js`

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

// Generate a share key for access to an iTwin without OAuth
// https://developer.bentley.com/apis/access-control-v2/operations/create-itwin-share/
Cesium.ITwinPlatform.defaultShareKey =
  "YOUR_TOKEN";

const viewer = new Cesium.Viewer("cesiumContainer", {
  timeline: false,
  animation: false,
  sceneModePicker: false,
  baseLayerPicker: false,
});
viewer.scene.skyAtmosphere.show = true;

const tileset = await Cesium.ITwinData.createTilesetForRealityDataId({
  iTwinId: "535a24a3-9b29-4e23-bb5d-9cedb524c743",
  realityDataId: "85897090-3bcc-470b-bec7-20bb639cc1b9",
});
viewer.scene.primitives.add(tileset);
tileset.maximumScreenSpaceError = 2;

// Create the imagery layer for Bing Maps (labels only)
const labelImageryLayer = Cesium.ImageryLayer.fromProviderAsync(
  Cesium.IonImageryProvider.fromAssetId(2411391),
);
tileset.imageryLayers.add(labelImageryLayer);

Sandcastle.addToggleButton(
  "Show labels",
  labelImageryLayer.show,
  function (checked) {
    labelImageryLayer.show = checked;
  },
);

// Look at Philadelphia
viewer.scene.camera.setView({
  destination: new Cesium.Cartesian3(
    1252289.5782535905,
    -4732887.700120302,
    4075105.3952877373,
  ),
  orientation: new Cesium.HeadingPitchRoll(
    6.130466027267037,
    -1.1315283015826818,
    6.2831472551984575,
  ),
});
```
