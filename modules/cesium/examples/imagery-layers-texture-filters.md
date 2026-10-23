# imagery-layers-texture-filters

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/imagery-layers-texture-filters/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);

  #slider {
    position: absolute;
    left: 50%;
    top: 0px;
    background-color: #d3d3d3;
    width: 2px;
    height: 100%;
    z-index: 9999;
  }

  #slider:hover {
    cursor: ew-resize;
  }

  .split-label {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(42, 42, 42, 0.8);
    padding: 8px;
    border-radius: 4px;
    z-index: 9999;
    font-size: large;
    font-weight: bold;
    text-align: center;
  }
  .split-label.left {
    left: 0;
  }
  .split-label.right {
    right: 0;
  }
</style>

<div id="cesiumContainer" class="fullSize">
  <div id="slider"></div>
  <div class="split-label left">Magnification<br />Linear</div>
  <div class="split-label right">Magnification<br />Nearest</div>
</div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar"></div>
```

## 脚本

```js
import * as Cesium from "cesium";

const viewer = new Cesium.Viewer("cesiumContainer");
viewer.camera.flyTo({
  destination: Cesium.Rectangle.fromDegrees(-84, 43, -80, 47),
});

const layers = viewer.imageryLayers;
layers.removeAll();

const layerLinear = Cesium.ImageryLayer.fromProviderAsync(
  Cesium.TileMapServiceImageryProvider.fromUrl(
    Cesium.buildModuleUrl("Assets/Textures/NaturalEarthII"),
  ),
);
layers.add(layerLinear);

const layerNearest = Cesium.ImageryLayer.fromProviderAsync(
  Cesium.TileMapServiceImageryProvider.fromUrl(
    Cesium.buildModuleUrl("Assets/Textures/NaturalEarthII"),
  ),
);
layers.add(layerNearest);

// Set the texture minification and magnification filters of layerNearest. Default is LINEAR.
layerNearest.minificationFilter = Cesium.TextureMinificationFilter.NEAREST;
layerNearest.magnificationFilter = Cesium.TextureMagnificationFilter.NEAREST;

// The remaining code installs a split layer so the effect of the texture filters becomes apparent.

layerNearest.splitDirection = Cesium.SplitDirection.RIGHT;

const slider = document.getElementById("slider");
viewer.scene.splitPosition =
  slider.offsetLeft / slider.parentElement.offsetWidth;

let dragStartX = 0;

document
  .getElementById("slider")
  .addEventListener("mousedown", mouseDown, false);
window.addEventListener("mouseup", mouseUp, false);

function mouseUp() {
  window.removeEventListener("mousemove", sliderMove, true);
}

function mouseDown(e) {
  const slider = document.getElementById("slider");
  dragStartX = e.clientX - slider.offsetLeft;
  window.addEventListener("mousemove", sliderMove, true);
}

function sliderMove(e) {
  const slider = document.getElementById("slider");
  const splitPosition =
    (e.clientX - dragStartX) / slider.parentElement.offsetWidth;
  slider.style.left = `${100.0 * splitPosition}%`;
  viewer.scene.splitPosition = splitPosition;
}
```
