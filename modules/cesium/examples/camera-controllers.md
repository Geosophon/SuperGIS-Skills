# camera-controllers

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/camera-controllers/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);

  th,
  td {
    text-align: left;
    padding: 0.1em 0.5em;
  }
</style>
<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar">
  <table>
    <tr>
      <th>Scenario</th>
      <td colspan="2" id="sceneToolbar"></td>
    </tr>
    <tr>
      <th></th>
      <th colspan="2">Camera Controls</th>
    </tr>
    <tr>
      <th>Pan</th>
      <td>Left click + drag</td>
      <td></td>
    </tr>
    <tr>
      <th>Tilt</th>
      <td>Right click + vertical drag</td>
      <td><kbd>ctrl</kbd> + Right click + vertical drag</td>
    </tr>
    <tr>
      <th>Orbit</th>
      <td>Right click + horizontal drag</td>
      <td><kbd>ctrl</kbd> + Right click + horizontal drag</td>
    </tr>
    <tr>
      <th>Zoom</th>
      <td>Middle click + vertical drag</td>
      <td>Mouse wheel / Scroll</td>
    </tr>
  </table>
</div>
```

## 脚本

```js
import * as Cesium from "cesium";
import Sandcastle from "Sandcastle";

const viewer = new Cesium.Viewer("cesiumContainer");
const scene = viewer.scene;

/* --- Camera Controller Setup --- */

// Disable the default camera controls
scene.screenSpaceCameraController.enableInputs = false;
scene.screenSpaceCameraController.enableCollisionDetection = false;

// Set up the modular camera controllers
const panController = new Cesium.HybridScreenSpacePanCameraController();
viewer.addController(panController);

const tiltController = new Cesium.ScreenSpaceTiltOrbitCameraController();
viewer.addController(tiltController);

const zoomController = new Cesium.ScreenSpaceZoomCameraController();
viewer.addController(zoomController);

/* --- Scene and Asset Setup --- */

Sandcastle.addDefaultToolbarMenu(
  [
    {
      text: "Power plant asset",
      onselect: () => tryLoadScene(plantScene),
    },
    {
      text: "Subsurface mining asset",
      onselect: () => tryLoadScene(mineScene),
    },
  ],
  "sceneToolbar",
);

async function plantScene() {
  const tileset = await Cesium.Cesium3DTileset.fromIonAssetId(2464651);
  scene.primitives.add(tileset);

  viewer.clock.currentTime = Cesium.JulianDate.fromIso8601(
    "2022-08-01T00:00:00Z",
  );

  viewer.zoomTo(
    tileset,
    new Cesium.HeadingPitchRange(
      0.5,
      -0.2,
      tileset.boundingSphere.radius * 4.0,
    ),
  );
}

async function mineScene() {
  const model = await Cesium.Model.fromGltfAsync({
    url: "../../SampleData/models/ParcLeadMine/ParcLeadMine.glb",
    modelMatrix: Cesium.Transforms.eastNorthUpToFixedFrame(
      Cesium.Cartesian3.fromDegrees(-3.82518, 53.11728, -500.0),
    ),
  });
  scene.primitives.add(model);

  viewer.clock.currentTime = Cesium.JulianDate.fromIso8601(
    "2022-08-01T00:00:00Z",
  );
  scene.camera.setView({
    destination: new Cesium.Cartesian3(
      3827058.651471591,
      -256575.7981065622,
      5078738.238484612,
    ),
    orientation: new Cesium.HeadingPitchRoll(2.0, -0.2, 0.0),
    endTransform: Cesium.Matrix4.IDENTITY,
  });
}

async function tryLoadScene(loadScene) {
  scene.primitives.removeAll();

  try {
    await loadScene();
  } catch (error) {
    console.log(`Error loading scene: ${error}`);
  }
}
```
