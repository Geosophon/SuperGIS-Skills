# arcgis-mapserver

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/arcgis-mapserver/main.js`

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

/* eslint-disable no-unused-vars */

// An ArcGIS Access Token is required to authenticate requests to an ArcGIS Image Tile service.
// To access secure ArcGIS resources, you need to create an ArcGIS developer account at https://developers.arcgis.com/,
// then implement an authentication method to obtain an access token. See https://developers.arcgis.com/documentation/mapping-apis-and-services/security

// The access token can be assigned globally:
// Cesium.ArcGisMapService.defaultAccessToken = <token>;
// or as a token parameter when creating the ArcGisMapServeImageryProvider.
// const viewer = new Cesium.Viewer("cesiumContainer", {
//   baseLayer: Cesium.ImageryLayer.fromProviderAsync(
//     Cesium.ArcGisMapServerImageryProvider.fromBasemapType(
//       Cesium.ArcGisBaseMapType.SATELLITE, {
//         token: "<token>"
//   })),
// });
const viewer = new Cesium.Viewer("cesiumContainer", {
  baseLayer: Cesium.ImageryLayer.fromProviderAsync(
    Cesium.ArcGisMapServerImageryProvider.fromBasemapType(
      Cesium.ArcGisBaseMapType.SATELLITE,
      // other supported styles include:
      // Cesium.ArcGisMapServerImageryProvider.HILLSHADE
      // Cesium.ArcGisMapServerImageryProvider.OCEANS
    ),
  ),
});
```
