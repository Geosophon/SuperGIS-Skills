# imagery-adjustment

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/imagery-adjustment/main.js`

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
        <td>Brightness</td>
        <td>
          <input
            type="range"
            min="0"
            max="3"
            step="0.02"
            data-bind="value: brightness, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: brightness" />
        </td>
      </tr>
      <tr>
        <td>Contrast</td>
        <td>
          <input
            type="range"
            min="0"
            max="3"
            step="0.02"
            data-bind="value: contrast, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: contrast" />
        </td>
      </tr>
      <tr>
        <td>Hue</td>
        <td>
          <input
            type="range"
            min="0"
            max="3"
            step="0.02"
            data-bind="value: hue, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: hue" />
        </td>
      </tr>
      <tr>
        <td>Saturation</td>
        <td>
          <input
            type="range"
            min="0"
            max="3"
            step="0.02"
            data-bind="value: saturation, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: saturation" />
        </td>
      </tr>
      <tr>
        <td>Gamma</td>
        <td>
          <input
            type="range"
            min="0"
            max="3"
            step="0.02"
            data-bind="value: gamma, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: gamma" />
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
const imageryLayers = viewer.imageryLayers;

// The viewModel tracks the state of our mini application.
const viewModel = {
  brightness: 0,
  contrast: 0,
  hue: 0,
  saturation: 0,
  gamma: 0,
};
// Convert the viewModel members into knockout observables.
Cesium.knockout.track(viewModel);

// Bind the viewModel to the DOM elements of the UI that call for it.
const toolbar = document.getElementById("toolbar");
Cesium.knockout.applyBindings(viewModel, toolbar);

// Make the active imagery layer a subscriber of the viewModel.
function subscribeLayerParameter(name) {
  Cesium.knockout.getObservable(viewModel, name).subscribe(function (newValue) {
    if (imageryLayers.length > 0) {
      const layer = imageryLayers.get(0);
      layer[name] = newValue;
    }
  });
}
subscribeLayerParameter("brightness");
subscribeLayerParameter("contrast");
subscribeLayerParameter("hue");
subscribeLayerParameter("saturation");
subscribeLayerParameter("gamma");

imageryLayers.get(0).saturation = 3.0;

// Make the viewModel react to base layer changes.
function updateViewModel() {
  if (imageryLayers.length > 0) {
    const layer = imageryLayers.get(0);
    viewModel.brightness = layer.brightness;
    viewModel.contrast = layer.contrast;
    viewModel.hue = layer.hue;
    viewModel.saturation = layer.saturation;
    viewModel.gamma = layer.gamma;
  }
}
imageryLayers.layerAdded.addEventListener(updateViewModel);
imageryLayers.layerRemoved.addEventListener(updateViewModel);
imageryLayers.layerMoved.addEventListener(updateViewModel);
updateViewModel();
```
