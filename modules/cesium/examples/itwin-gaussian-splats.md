# itwin-gaussian-splats

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/itwin-gaussian-splats/main.js`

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

// Generate a share key for access to an iTwin without OAuth
// https://developer.bentley.com/apis/access-control-v2/operations/create-itwin-share/
Cesium.ITwinPlatform.defaultShareKey =
  "YOUR_TOKEN";

// For alternative forms of authentication you can use, visit https://developer.bentley.com/apis/overview/authorization/. Then set your access token like this:
// Cesium.ITwinPlatform.defaultAccessToken = 'your token'

const viewer = new Cesium.Viewer("cesiumContainer", {
  terrain: Cesium.Terrain.fromWorldTerrain(),
  animation: false,
  timeline: false,
});
viewer.baseLayerPicker.viewModel.selectedImagery =
  viewer.baseLayerPicker.viewModel.imageryProviderViewModels[2];

// Create tileset for the reality data gaussian splats
const realityMesh = await Cesium.ITwinData.createTilesetForRealityDataId({
  iTwinId: "04ba725f-f3c0-4f30-8014-a4488cbd612d",
  realityDataId: "4afd5d69-3ba7-491d-86cd-3d86d43db907",
  tilesetOptions: {
    // Move the mesh down slightly to align with Cesium World Terrain
    modelMatrix: Cesium.Matrix4.fromTranslation(
      new Cesium.Cartesian3(-1, 9, -8),
    ),
  },
});
viewer.scene.primitives.add(realityMesh);

// // Set up a camera facing the dam
viewer.zoomTo(realityMesh, new Cesium.HeadingPitchRange(0, -0.5, 100));
```
