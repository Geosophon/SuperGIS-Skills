# video

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/cesium/packages/sandcastle/gallery/video/main.js`

## 页面

```html
<style>
  @import url(../templates/bucket.css);

  #trailer {
    position: absolute;
    bottom: 75px;
    right: 0;
    width: 320px;
    height: 180px;
  }
</style>

<div id="cesiumContainer" class="fullSize"></div>
<div id="loadingOverlay"><h1>Loading...</h1></div>
<div id="toolbar"></div>

<video id="trailer" muted="" autoplay="" loop="" crossorigin="" controls="">
  <source
    src="https://cesium.com/public/SandcastleSampleData/big-buck-bunny_trailer.webm"
    type="video/webm"
  />
  <source
    src="https://cesium.com/public/SandcastleSampleData/big-buck-bunny_trailer.mp4"
    type="video/mp4"
  />
  <source
    src="https://cesium.com/public/SandcastleSampleData/big-buck-bunny_trailer.mov"
    type="video/quicktime"
  />
  Your browser does not support the <code>video</code> element.
</video>
```

## 脚本

```js
import * as Cesium from "cesium";
import Sandcastle from "Sandcastle";

const viewer = new Cesium.Viewer("cesiumContainer", {
  showRenderLoopErrors: false,
  shouldAnimate: true,
});

const videoElement = /** @type {HTMLVideoElement} */ (
  document.getElementById("trailer")
);

const sphere = viewer.entities.add({
  position: Cesium.Cartesian3.fromDegrees(-79, 39, 1000),
  ellipsoid: {
    radii: new Cesium.Cartesian3(1000, 1000, 1000),
    material: videoElement,
  },
});

viewer.trackedEntity = sphere;

let synchronizer;
Sandcastle.addToggleButton("Clock synchronization", false, function (checked) {
  // By default, the video plays normally and simply shows
  // whatever frame the video is currently on.
  // We can synchronize the video with the scene clock
  // using a VideoSynchronizer.

  if (Cesium.defined(synchronizer)) {
    synchronizer = synchronizer.destroy();
    videoElement.playbackRate = 1.0;
    return;
  }

  synchronizer = new Cesium.VideoSynchronizer({
    clock: viewer.clock,
    element: videoElement,
  });
});

// Since it's just an image material, we can modify the number
// of times the video repeats in each direction..
let isRepeating = true;
Sandcastle.addToggleButton("Image Repeat", isRepeating, function (checked) {
  isRepeating = checked;
});

const material = /** @type {Cesium.ImageMaterialProperty} */ (
  sphere.ellipsoid.material
);

material.repeat = new Cesium.CallbackProperty(function (time, result) {
  if (!Cesium.defined(result)) {
    result = new Cesium.Cartesian2();
  }
  if (isRepeating) {
    result.x = 8;
    result.y = 8;
  } else {
    result.x = 1;
    result.y = 1;
  }
  return result;
}, false);

// Like Image, the video element doesn't have to be part of the DOM or
// otherwise on the screen to be used as a texture.
Sandcastle.addToggleButton("Video Overlay", true, function (checked) {
  if (checked) {
    videoElement.style.display = "";
  } else {
    videoElement.style.display = "none";
  }
});

// Older browsers do not support WebGL video textures,
// put up a friendly error message indicating such.
viewer.scene.renderError.addEventListener(function () {
  if (!videoElement.paused) {
    videoElement.pause();
  }
  viewer.cesiumWidget.showErrorPanel(
    "This browser does not support cross-origin WebGL video textures.",
    "",
    "",
  );
});
```
