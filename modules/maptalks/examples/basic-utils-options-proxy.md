# basic/utils/options-proxy

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/utils/options-proxy/index.html`

## 页面

```html
<div class="panel">
  <div class="item">
    <label for="scales">Map centerCross</label>
    <input type="checkbox" id="centercross" />
  </div>
  <div class="item">
    <label>Layer opacity</label>
    <input
      type="range"
      id="layeropacity"
      min="0"
      max="1"
      step="0.1"
      value="1"
    />
  </div>
  <div class="item">
    <label>visible</label>
    <input type="checkbox" id="visible" checked />
  </div>
</div>
<div id="map" class="container"></div>
```

## 脚本

```js
const baseLayer = new maptalks.TileLayer("base", {
  urlTemplate: "{urlTemplate}",
  subdomains: ["a", "b", "c", "d"],
  attribution: "{attribution}",
});

const map = new maptalks.Map("map", {
  center: [100.63299495279648, 30.895363667711848],
  zoom: 3,
  pitch: 0,
  attribution: true,
  zoomControl: true,
  baseLayer: baseLayer,
});

const layer = new maptalks.VectorLayer("layer").addTo(map);
const point = new maptalks.Marker(map.getCenter());
layer.addGeometry(point);

const uiMarker = new maptalks.ui.UIMarker(map.getCenter(), {
  content: '<div class="text_marker">maptalks</div>',
  dy: -100,
}).addTo(map);

function getEle(selector) {
  if (document.querySelector) {
    return document.querySelector(selector);
  }
  return document.getElementById(selector.substring(1, Infinity));
}

function on(ele, type, hanlder) {
  ele.addEventListener(type, hanlder);
}

on(getEle("#centercross"), "change", function () {
  map.options.centerCross = this.checked;
});

on(getEle("#layeropacity"), "change", function () {
  baseLayer.options.opacity = parseFloat(this.value);
  layer.options.opacity = parseFloat(this.value);
});

on(getEle("#visible"), "change", function () {
  baseLayer.options.visible = this.checked;
  layer.options.visible = this.checked;
  uiMarker.options.visible = this.checked;
});
```
