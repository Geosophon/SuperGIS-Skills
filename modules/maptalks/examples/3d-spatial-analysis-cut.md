# 3d/spatial-analysis/cut

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/3d/spatial-analysis/cut/index.html`

## 页面

```html
<script type="text/javascript" src="https://maptalks.com/api/maptalks.analysis.js"></script>
<link href="http://localhost:6688/packages/analysis/demo/js/light.css"/>
<script type="text/javascript" src="https://maptalks.com/api/transcoders.draco.js"></script>
<script type="text/javascript" src="/lib/mt.gui.min.js"></script>
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [108.9605239272878, 34.21955775963946],
  zoom: 15,
  pitch: 70,
  bearing: 135,
  lights: {
    ambient: {
      color: [0.8, 0.8, 0.8],
      exposure: 1.5,
    },
    directional: {
      color: [1, 1, 1],
      direction: [1, 1, -1],
    },
  },
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png",
    subdomains: ["a", "b", "c", "d"]
  }),
});
const center = map.getCenter();
const gltfLayer = new maptalks.GLTFLayer("gltf");

const gltfMarker = new maptalks.GLTFMarker(
  center,
  {
    symbol: {
      shadow: true,
      url: "{res}/gltf/koncepcja/scene.gltf",
      scaleX: 30,
      scaleY: 30,
      scaleZ: 30
    }
  }
).addTo(gltfLayer);

const sceneConfig = {
  environment: {
    enable: true,
    mode: 1,
    level: 1,
    brightness: 1
  },
  shadow: {
    enable: true,
    opacity: 0.5,
    color: [0, 0, 0]
  },
  postProcess: {
    enable: true,
  }
};
/**start**/
const groupGLLayer = new maptalks.GroupGLLayer("gl", [gltfLayer], {
  sceneConfig
}).addTo(map);
cutAnalysis = new maptalks.CutAnalysis({
  position: [center.x, center.y, 10],
  rotation: [45, 0, 0],
  scale: [8, 8, 8],
});
cutAnalysis.addTo(groupGLLayer);
/**end**/

const gui = new mt.GUI();
gui
  .add({
    type: "button",
    label: "重置",
    role: "clear",
  })
  .onClick(() => {
    cutAnalysis.reset();
  });
```
