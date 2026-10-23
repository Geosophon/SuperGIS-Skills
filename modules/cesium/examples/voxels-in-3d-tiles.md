# voxels-in-3d-tiles

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/voxels-in-3d-tiles/main.js`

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

const viewer = new Cesium.Viewer("cesiumContainer", {
  baseLayer: Cesium.ImageryLayer.fromProviderAsync(
    Cesium.TileMapServiceImageryProvider.fromUrl(
      Cesium.buildModuleUrl("Assets/Textures/NaturalEarthII"),
    ),
  ),
  baseLayerPicker: false,
  geocoder: false,
  animation: false,
  timeline: false,
});

viewer.extend(Cesium.viewerVoxelInspectorMixin);
viewer.scene.debugShowFramesPerSecond = true;

function createPrimitive(provider) {
  viewer.scene.primitives.removeAll();

  const voxelPrimitive = viewer.scene.primitives.add(
    new Cesium.VoxelPrimitive({ provider }),
  );

  voxelPrimitive.nearestSampling = true;

  viewer.voxelInspector.viewModel.voxelPrimitive = voxelPrimitive;
  viewer.camera.flyToBoundingSphere(voxelPrimitive.boundingSphere, {
    duration: 0.0,
  });

  return voxelPrimitive;
}

Sandcastle.addToolbarMenu([
  {
    text: "Box - 3D Tiles",
    onselect: async function () {
      const provider = await Cesium.Cesium3DTilesVoxelProvider.fromUrl(
        "../../SampleData/Cesium3DTiles/Voxel/VoxelBox3DTiles/tileset.json",
      );
      createPrimitive(provider);
    },
  },
  {
    text: "Cylinder - 3D Tiles",
    onselect: async function () {
      const provider = await Cesium.Cesium3DTilesVoxelProvider.fromUrl(
        "../../SampleData/Cesium3DTiles/Voxel/VoxelCylinder3DTiles/tileset.json",
      );
      createPrimitive(provider);
    },
  },
  {
    text: "Ellipsoid - 3D Tiles",
    onselect: async function () {
      const provider = await Cesium.Cesium3DTilesVoxelProvider.fromUrl(
        "../../SampleData/Cesium3DTiles/Voxel/VoxelEllipsoid3DTiles/tileset.json",
      );
      createPrimitive(provider);
    },
  },
  {
    text: "Box - 3D Tiles 2.0",
    onselect: async function () {
      const provider = await Cesium.Cesium3DTilesVoxelProvider.fromGltf(
        "../../SampleData/Cesium3DTiles/Voxel/VoxelBox3DTiles2/voxels.tileset.gltf",
      );
      createPrimitive(provider);
    },
  },
]);
```
