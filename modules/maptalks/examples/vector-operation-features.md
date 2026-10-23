# vector/operation/features

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/operation/features/index.html`

## 页面

```html
<script type="text/javascript" src="/lib/mt.gui.min.js"></script>

<div id="map" class="container"></div>
<div id="info">请左键点击地图，当前点击的图层：<span id="layers">无</span></div>
```

## 脚本

```js
/**start**/
const map = new maptalks.Map("map", {
  center: [-110.01171, 53.277809],
  zoom: 16,
  zoomControl: true
});

const vtLayer = new maptalks.VectorTileLayer("vt", {
  urlTemplate: "http://tile.maptalks.com/test/planet-single/{z}/{x}/{y}.mvt",
  features: false,
  style: "{res}/styles/maptalks-common/style.json"
});

const groupLayer = new maptalks.GroupGLLayer("group", [vtLayer]).addTo(map);

map.on("click", (e) => {
  const identifiedData = vtLayer.identify(e.coordinate, { tolerance: 2 });
  const layers = getLayers(identifiedData);
  document.getElementById("layers").innerText = !layers ? "无" : layers;
});

function setFeatures(value) {
  vtLayer.config({
    features: value
  });
}

function getLayers(identifiedData) {
  if (!identifiedData.length) {
    return "";
  }
  console.log(identifiedData);
  const layers = identifiedData.map((data) => data.data.feature.layer);
  return layers.join(", ");
}
/**end**/

const gui = new mt.GUI();

gui
  .add({
    type: "checkbox",
    label: "features",
    value: false
  })
  .onChange((value) => {
    setFeatures(value);
  });
```
