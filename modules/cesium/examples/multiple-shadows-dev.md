# multiple-shadows-dev

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/multiple-shadows-dev/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);

  #toolbar input[type="range"] {
    width: 70px;
  }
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
  scene3DOnly: true,
  infoBox: false,
  selectionIndicator: false,
  timeline: false,
  terrain: Cesium.Terrain.fromWorldTerrain(),
});

const scene = viewer.scene;
const camera = scene.camera;

scene.debugShowFramesPerSecond = true;

function addPrimitive(lon, lat, height, heading) {
  const center = Cesium.Cartesian3.fromRadians(lon, lat, height);

  const pointLightCamera = new Cesium.Camera(scene);
  pointLightCamera.position = center;

  camera.lookAt(center, new Cesium.Cartesian3(25.0, 25.0, 30.0));
  camera.lookAtTransform(Cesium.Matrix4.IDENTITY);

  const shadowMap = new Cesium.ShadowMap({
    context: scene.context,
    lightCamera: pointLightCamera,
    isPointLight: true,
    softShadows: false,
  });

  shadowMap.enabled = true;

  (async () => {
    try {
      const model = scene.primitives.add(
        await Cesium.Model.fromGltfAsync({
          url: "../../SampleData/models/ShadowTester/Shadow_Tester_Point.glb",
          modelMatrix: Cesium.Transforms.headingPitchRollToFixedFrame(
            center,
            new Cesium.HeadingPitchRoll(heading, 0.0, 0.0),
          ),
        }),
      );

      model.readyEvent.addEventListener(() => {
        // Play and loop all animations at half-speed
        model.activeAnimations.addAll({
          multiplier: 0.5,
          loop: Cesium.ModelAnimationLoop.REPEAT,
        });
      });
    } catch (error) {
      window.alert(error);
    }
  })();

  return shadowMap;
}

const longitude = -1.3324415110874286;
const latitude = 0.6954224325279967;
const height = 200.0;

const shadowMap1 = addPrimitive(longitude + 0.00005, latitude, height, 0.0);
const shadowMap2 = addPrimitive(longitude - 0.00005, latitude, height, Math.PI);

shadowMap1.debugShow = true;
shadowMap2.debugShow = false;

Sandcastle.addToolbarButton("Debug Toggle", function () {
  shadowMap1.debugShow = !shadowMap1.debugShow;
  shadowMap2.debugShow = !shadowMap2.debugShow;
});

scene.shadowMap = shadowMap1;

// Workaround until Cesium supports multiple light sources
const CustomPrimitive = function (shadowMap) {
  this.shadowMap = shadowMap;
};

CustomPrimitive.prototype.update = function (frameState) {
  frameState.shadowMaps.push(this.shadowMap);
};

scene.primitives.add(new CustomPrimitive(shadowMap2));
```
