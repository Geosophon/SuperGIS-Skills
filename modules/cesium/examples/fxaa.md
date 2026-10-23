# fxaa

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/fxaa/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer", {
  terrain: Cesium.Terrain.fromWorldTerrain(),
});

viewer.scene.camera.setView({
  destination: new Cesium.Cartesian3(
    1331419.302230775,
    -4656681.5022043325,
    4136232.6465900405,
  ),
  orientation: new Cesium.HeadingPitchRoll(
    6.032455545102689,
    -0.056832496140112765,
    6.282360923090216,
  ),
  endTransform: Cesium.Matrix4.IDENTITY,
});

viewer.scene.postProcessStages.fxaa.enabled = true;

Sandcastle.addToggleButton("FXAA", true, function (checked) {
  viewer.scene.postProcessStages.fxaa.enabled = checked;
});

try {
  const tileset = await Cesium.Cesium3DTileset.fromIonAssetId(75343);
  viewer.scene.primitives.add(tileset);
} catch (error) {
  console.log(`Error loading tileset: ${error}`);
}
```
