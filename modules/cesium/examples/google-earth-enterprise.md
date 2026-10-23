# google-earth-enterprise

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/google-earth-enterprise/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer", {
  baseLayerPicker: false,
});

try {
  const geeMetadata = await Cesium.GoogleEarthEnterpriseMetadata.fromUrl(
    new Cesium.Resource({
      url: "http://www.earthenterprise.org/3d",
      proxy: new Cesium.DefaultProxy("/proxy/"),
    }),
  );

  viewer.scene.terrainProvider =
    Cesium.GoogleEarthEnterpriseTerrainProvider.fromMetadata(geeMetadata);

  const layers = viewer.scene.imageryLayers;
  const blackMarble = new Cesium.ImageryLayer(
    new Cesium.GoogleEarthEnterpriseImageryProvider({
      metadata: geeMetadata,
    }),
  );
  layers.add(blackMarble);
} catch (error) {
  console.log(`Failed to create Google Earth providers from metadata. Confirm GEE service is correctly configured.
          ${error}`);
}

// Start off looking at San Francisco.
viewer.camera.setView({
  destination: Cesium.Rectangle.fromDegrees(-123.0, 36.0, -121.7, 39.0),
});
```
