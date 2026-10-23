# bloom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/bloom/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);
</style>
<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar">
  <table>
    <tbody>
      <tr>
        <td>Bloom</td>
        <td><input type="checkbox" data-bind="checked: show" /></td>
      </tr>
      <tr>
        <td>Glow only</td>
        <td><input type="checkbox" data-bind="checked: glowOnly" /></td>
      </tr>
      <tr>
        <td>Contrast</td>
        <td>
          <input
            type="range"
            min="-255.0"
            max="255.0"
            step="0.01"
            data-bind="value: contrast, valueUpdate: 'input'"
          />
        </td>
      </tr>
      <tr>
        <td>Brightness</td>
        <td>
          <input
            type="range"
            min="-1.0"
            max="1.0"
            step="0.01"
            data-bind="value: brightness, valueUpdate: 'input'"
          />
        </td>
      </tr>
      <tr>
        <td>Delta</td>
        <td>
          <input
            type="range"
            min="1"
            max="5"
            step="0.01"
            data-bind="value: delta, valueUpdate: 'input'"
          />
        </td>
      </tr>
      <tr>
        <td>Sigma</td>
        <td>
          <input
            type="range"
            min="1"
            max="10"
            step="0.01"
            data-bind="value: sigma, valueUpdate: 'input'"
          />
        </td>
      </tr>
      <tr>
        <td>Step Size</td>
        <td>
          <input
            type="range"
            min="0"
            max="7"
            step="0.01"
            data-bind="value: stepSize, valueUpdate: 'input'"
          />
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

## 脚本

```js
import * as Cesium from "cesium";

const viewer = new Cesium.Viewer("cesiumContainer");

function createModel(url, x, y, height) {
  const position = Cesium.Cartesian3.fromDegrees(x, y, height);
  viewer.entities.add({
    name: url,
    position: position,
    model: {
      uri: url,
    },
  });
}

const numberOfBalloons = 13;
const lonIncrement = 0.00025;
const initialLon = -122.99875;
const lat = 44.0503706;
const height = 100.0;

const url = "../../SampleData/models/CesiumBalloon/CesiumBalloon.glb";

for (let i = 0; i < numberOfBalloons; ++i) {
  const lon = initialLon + i * lonIncrement;
  createModel(url, lon, lat, height);
}

const viewModel = {
  show: true,
  glowOnly: false,
  contrast: 128,
  brightness: -0.3,
  delta: 1.0,
  sigma: 3.78,
  stepSize: 5.0,
};

Cesium.knockout.track(viewModel);
const toolbar = document.getElementById("toolbar");
Cesium.knockout.applyBindings(viewModel, toolbar);
for (const name in viewModel) {
  if (viewModel.hasOwnProperty(name)) {
    Cesium.knockout.getObservable(viewModel, name).subscribe(updatePostProcess);
  }
}

function updatePostProcess() {
  const bloom = viewer.scene.postProcessStages.bloom;
  bloom.enabled = Boolean(viewModel.show);
  bloom.uniforms.glowOnly = Boolean(viewModel.glowOnly);
  bloom.uniforms.contrast = Number(viewModel.contrast);
  bloom.uniforms.brightness = Number(viewModel.brightness);
  bloom.uniforms.delta = Number(viewModel.delta);
  bloom.uniforms.sigma = Number(viewModel.sigma);
  bloom.uniforms.stepSize = Number(viewModel.stepSize);
}
updatePostProcess();

const target = Cesium.Cartesian3.fromDegrees(
  initialLon + lonIncrement,
  lat,
  height + 7.5,
);
const offset = new Cesium.Cartesian3(
  -37.048378684557974,
  -24.852967044804245,
  4.352023653686047,
);
viewer.scene.camera.lookAt(target, offset);
```
