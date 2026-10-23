# resolution-scaling

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/resolution-scaling/main.js`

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
        <td>Use Browser Recommended Resolution</td>
        <td>
          <input
            type="checkbox"
            data-bind="checked: useBrowserRecommendedResolution"
          />
        </td>
      </tr>
      <tr>
        <td>Resolution Scale</td>
        <td>
          <input
            type="range"
            min="0.1"
            max="2.0"
            step="0.1"
            data-bind="value: resolutionScale, valueUpdate: 'input'"
          />
          <input type="text" size="5" data-bind="value: resolutionScale" />
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

## 脚本

```js
import * as Cesium from "cesium";

// When browser recommended resolution is enabled, the viewer renders at
// CSS pixel resolution (96 dpi). Otherwise, the viewer renders at the
// screen's native resolution.
//
// Resolution scale applies an additional scaling factor to the
// WebGL canvas.
//
// For example, if the cesium container div is 500x500 pixels,
// window.devicePixelRatio is 2.0, and useBrowserRecommendedResolution
// is false, the WebGL canvas will be 1000x1000 pixels. Then if
// the resolutionScale is 0.25, the canvas will be scaled
// down to 250x250 pixels.

const viewer = new Cesium.Viewer("cesiumContainer");

const viewModel = {
  useBrowserRecommendedResolution: false,
  resolutionScale: 0.25,
};

Cesium.knockout.track(viewModel);
const toolbar = document.getElementById("toolbar");
Cesium.knockout.applyBindings(viewModel, toolbar);
for (const name in viewModel) {
  if (viewModel.hasOwnProperty(name)) {
    Cesium.knockout.getObservable(viewModel, name).subscribe(update);
  }
}

function update() {
  viewer.useBrowserRecommendedResolution =
    viewModel.useBrowserRecommendedResolution;

  let resolutionScale = Number(viewModel.resolutionScale);
  resolutionScale = !isNaN(resolutionScale) ? resolutionScale : 1.0;
  resolutionScale = Cesium.Math.clamp(resolutionScale, 0.1, 2.0);
  viewer.resolutionScale = resolutionScale;
}
update();
```
