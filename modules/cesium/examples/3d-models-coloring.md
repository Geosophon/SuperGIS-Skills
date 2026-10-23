# 3d-models-coloring

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/3d-models-coloring/main.js`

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
        <td><b>Model Color</b></td>
      </tr>
      <tr>
        <td>Mode</td>
        <td>
          <select
            data-bind="options: colorBlendModes, value: colorBlendMode"
          ></select>
        </td>
      </tr>
      <tr>
        <td>Color</td>
        <td><select data-bind="options: colors, value: color"></select></td>
      </tr>
      <tr>
        <td>Alpha</td>
        <td>
          <input
            type="range"
            min="0.0"
            max="1.0"
            step="0.01"
            data-bind="value: alpha, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: alpha" />
        </td>
      </tr>
      <tr>
        <td data-bind="style: { color: colorBlendAmountEnabled ? '' : 'gray'}">
          Mix
        </td>
        <td>
          <input
            type="range"
            min="0.0"
            max="1.0"
            step="0.01"
            data-bind="value: colorBlendAmount, valueUpdate: 'input', enable: colorBlendAmountEnabled"
          />
          <input
            type="text"
            size="5"
            data-bind="value: colorBlendAmount, enable: colorBlendAmountEnabled"
          />
        </td>
      </tr>
      <tr>
        <td><b>Model Silhouette</b></td>
      </tr>
      <tr>
        <td>Color</td>
        <td>
          <select
            data-bind="options: silhouetteColors, value: silhouetteColor"
          ></select>
        </td>
      </tr>
      <tr>
        <td>Alpha</td>
        <td>
          <input
            type="range"
            min="0.0"
            max="1.0"
            step="0.01"
            data-bind="value: silhouetteAlpha, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: silhouetteAlpha" />
        </td>
      </tr>
      <tr>
        <td>Size</td>
        <td>
          <input
            type="range"
            min="0.0"
            max="10.0"
            step="0.01"
            data-bind="value: silhouetteSize, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: silhouetteSize" />
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

## 脚本

```js
// @ts-nocheck

import * as Cesium from "cesium";
import Sandcastle from "Sandcastle";

const viewer = new Cesium.Viewer("cesiumContainer", {
  infoBox: false,
  selectionIndicator: false,
  shadows: true,
  shouldAnimate: true,
});

let entity;

/**
 * @param {string} colorBlendMode
 * @returns {Cesium.ColorBlendMode}
 */
function getColorBlendMode(colorBlendMode) {
  return Cesium.ColorBlendMode[colorBlendMode.toUpperCase()];
}

/**
 * @param {string} colorName
 * @param {string} alpha
 * @returns {Cesium.Color}
 */
function getColor(colorName, alpha) {
  const color = Cesium.Color[colorName.toUpperCase()];
  return Cesium.Color.fromAlpha(color, parseFloat(alpha));
}

// The viewModel tracks the state of our mini application.
const viewModel = {
  color: "Red",
  colors: ["White", "Red", "Green", "Blue", "Yellow", "Gray"],
  alpha: 1.0,
  colorBlendMode: "Highlight",
  colorBlendModes: ["Highlight", "Replace", "Mix"],
  colorBlendAmount: 0.5,
  colorBlendAmountEnabled: false,
  silhouetteColor: "Red",
  silhouetteColors: ["Red", "Green", "Blue", "Yellow", "Gray"],
  silhouetteAlpha: 1.0,
  silhouetteSize: 2.0,
};

// Convert the viewModel members into knockout observables.
Cesium.knockout.track(viewModel);

// Bind the viewModel to the DOM elements of the UI that call for it.
const toolbar = document.getElementById("toolbar");
Cesium.knockout.applyBindings(viewModel, toolbar);

Cesium.knockout
  .getObservable(viewModel, "color")
  .subscribe(function (newValue) {
    entity.model.color = getColor(newValue, viewModel.alpha);
  });

Cesium.knockout
  .getObservable(viewModel, "alpha")
  .subscribe(function (newValue) {
    entity.model.color = getColor(viewModel.color, newValue);
  });

Cesium.knockout
  .getObservable(viewModel, "colorBlendMode")
  .subscribe(function (newValue) {
    const colorBlendMode = getColorBlendMode(newValue);
    entity.model.colorBlendMode = colorBlendMode;
    viewModel.colorBlendAmountEnabled =
      colorBlendMode === Cesium.ColorBlendMode.MIX;
  });

Cesium.knockout
  .getObservable(viewModel, "colorBlendAmount")
  .subscribe(function (newValue) {
    entity.model.colorBlendAmount = parseFloat(newValue);
  });

Cesium.knockout
  .getObservable(viewModel, "silhouetteColor")
  .subscribe(function (newValue) {
    entity.model.silhouetteColor = getColor(
      newValue,
      viewModel.silhouetteAlpha,
    );
  });

Cesium.knockout
  .getObservable(viewModel, "silhouetteAlpha")
  .subscribe(function (newValue) {
    entity.model.silhouetteColor = getColor(
      viewModel.silhouetteColor,
      newValue,
    );
  });

Cesium.knockout
  .getObservable(viewModel, "silhouetteSize")
  .subscribe(function (newValue) {
    entity.model.silhouetteSize = parseFloat(newValue);
  });

function createModel(url, height) {
  viewer.entities.removeAll();

  const position = Cesium.Cartesian3.fromDegrees(
    -123.0744619,
    44.0503706,
    height,
  );
  const heading = Cesium.Math.toRadians(135);
  const pitch = 0;
  const roll = 0;
  const hpr = new Cesium.HeadingPitchRoll(heading, pitch, roll);
  const orientation = Cesium.Transforms.headingPitchRollQuaternion(
    position,
    hpr,
  );

  entity = viewer.entities.add({
    name: url,
    position: position,
    orientation: orientation,
    model: {
      uri: url,
      minimumPixelSize: 128,
      maximumScale: 20000,
      color: getColor(viewModel.color, viewModel.alpha),
      colorBlendMode: getColorBlendMode(viewModel.colorBlendMode),
      colorBlendAmount: parseFloat(viewModel.colorBlendAmount),
      silhouetteColor: getColor(
        viewModel.silhouetteColor,
        viewModel.silhouetteAlpha,
      ),
      silhouetteSize: parseFloat(viewModel.silhouetteSize),
    },
  });
  viewer.trackedEntity = entity;
}

const options = [
  {
    text: "Aircraft",
    onselect: function () {
      createModel("../../SampleData/models/CesiumAir/Cesium_Air.glb", 5000.0);
    },
  },
  {
    text: "Ground Vehicle",
    onselect: function () {
      createModel("../../SampleData/models/GroundVehicle/GroundVehicle.glb", 0);
    },
  },
  {
    text: "Hot Air Balloon",
    onselect: function () {
      createModel(
        "../../SampleData/models/CesiumBalloon/CesiumBalloon.glb",
        1000.0,
      );
    },
  },
  {
    text: "Milk Truck",
    onselect: function () {
      createModel(
        "../../SampleData/models/CesiumMilkTruck/CesiumMilkTruck.glb",
        0,
      );
    },
  },
  {
    text: "Skinned Character",
    onselect: function () {
      createModel("../../SampleData/models/CesiumMan/Cesium_Man.glb", 0);
    },
  },
];

Sandcastle.addToolbarMenu(options);

Sandcastle.addToggleButton("Shadows", viewer.shadows, function (checked) {
  viewer.shadows = checked;
});
```
