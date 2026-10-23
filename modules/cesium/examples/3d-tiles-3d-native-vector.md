# 3d-tiles-3d-native-vector

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/3d-tiles-3d-native-vector/main.js`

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

const terrain = await Cesium.Terrain.fromWorldTerrain();
const viewer = new Cesium.Viewer("cesiumContainer", { terrain });

try {
  const tileset = await Cesium.Cesium3DTileset.fromIonAssetId(5135767);
  viewer.scene.primitives.add(tileset);

  const tilesetVector = await Cesium.Cesium3DTileset.fromIonAssetId(5135764);
  viewer.scene.primitives.add(tilesetVector);

  tilesetVector.style = new Cesium.Cesium3DTileStyle({
    color: "color('cyan')",
    lineWidth: 3,
  });

  await viewer.zoomTo(tileset);

  // Apply the default style if it exists
  const extras = tileset.asset.extras;
  if (
    Cesium.defined(extras) &&
    Cesium.defined(extras.ion) &&
    Cesium.defined(extras.ion.defaultStyle)
  ) {
    tileset.style = new Cesium.Cesium3DTileStyle(extras.ion.defaultStyle);
  }
} catch (error) {
  console.log(error);
}
```
