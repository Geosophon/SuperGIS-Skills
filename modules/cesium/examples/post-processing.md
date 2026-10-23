# post-processing

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/post-processing/main.js`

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
        <td>Silhouette</td>
        <td><input type="checkbox" data-bind="checked: silhouette" /></td>
      </tr>
      <tr>
        <td>Black and White</td>
        <td>
          <input type="checkbox" data-bind="checked: blackAndWhiteShow" />
        </td>
        <td>
          <input
            type="range"
            min="1"
            max="10"
            step="1"
            data-bind="value: blackAndWhiteGradations, valueUpdate: 'input'"
          />
        </td>
      </tr>
      <tr>
        <td>Brightness</td>
        <td>
          <input type="checkbox" data-bind="checked: brightnessShow" />
        </td>
        <td>
          <input
            type="range"
            min="0"
            max="1"
            step="0.01"
            data-bind="value: brightnessValue, valueUpdate: 'input'"
          />
        </td>
      </tr>
      <tr>
        <td>Night Vision</td>
        <td>
          <input type="checkbox" data-bind="checked: nightVisionShow" />
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

## 脚本

```js
import * as Cesium from "cesium";

const viewer = new Cesium.Viewer("cesiumContainer", {
  shouldAnimate: true,
});

const position = Cesium.Cartesian3.fromDegrees(-123.0744619, 44.0503706);
const url = "../../SampleData/models/CesiumMan/Cesium_Man.glb";
viewer.trackedEntity = viewer.entities.add({
  name: url,
  position: position,
  model: {
    uri: url,
  },
});

const viewModel = {
  blackAndWhiteShow: false,
  blackAndWhiteGradations: 5.0,
  brightnessShow: false,
  brightnessValue: 0.5,
  nightVisionShow: false,
  silhouette: true,
};

Cesium.knockout.track(viewModel);
const toolbar = document.getElementById("toolbar");
Cesium.knockout.applyBindings(viewModel, toolbar);
for (const name in viewModel) {
  if (viewModel.hasOwnProperty(name)) {
    Cesium.knockout.getObservable(viewModel, name).subscribe(updatePostProcess);
  }
}

if (!Cesium.PostProcessStageLibrary.isSilhouetteSupported(viewer.scene)) {
  window.alert("This browser does not support the silhouette post process.");
}

const stages = viewer.scene.postProcessStages;
const silhouette = stages.add(
  Cesium.PostProcessStageLibrary.createSilhouetteStage(),
);
const blackAndWhite = stages.add(
  Cesium.PostProcessStageLibrary.createBlackAndWhiteStage(),
);
const brightness = stages.add(
  Cesium.PostProcessStageLibrary.createBrightnessStage(),
);
const nightVision = stages.add(
  Cesium.PostProcessStageLibrary.createNightVisionStage(),
);

function updatePostProcess() {
  silhouette.enabled = Boolean(viewModel.silhouette);
  silhouette.uniforms.color = Cesium.Color.YELLOW;
  blackAndWhite.enabled = Boolean(viewModel.blackAndWhiteShow);
  blackAndWhite.uniforms.gradations = Number(viewModel.blackAndWhiteGradations);
  brightness.enabled = Boolean(viewModel.brightnessShow);
  brightness.uniforms.brightness = Number(viewModel.brightnessValue);
  nightVision.enabled = Boolean(viewModel.nightVisionShow);
}
updatePostProcess();
```
