# basic/ui-control/uimarker-align

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/uimarker-align/index.html`

## 页面

```html
<div class="panel">
  <div class="item">
    <label>horizontalAlignment</label>

    <select name="horizontalAlignment" id="horizontalAlignment" value="middle">
      <option value="middle">middle</option>
      <option value="left">left</option>
      <option value="right">right</option>
    </select>
  </div>
  <div class="item">
    <label>verticalAlignment</label>

    <select name="verticalAlignment" id="verticalAlignment" value="middle">
      <option value="middle">middle</option>
      <option value="top">top</option>
      <option value="bottom">bottom</option>
    </select>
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
  center: [114.26012989831725, 30.616193225646924],
  zoom: 18,
  pitch: 60,
  attribution: true,
  zoomControl: true,
  baseLayer: baseLayer,
});

const center = map.getCenter();

const layer = new maptalks.VectorLayer("layer", {
  enableAltitude: true,
}).addTo(map);
const point = new maptalks.Marker(center, {
  symbol: {
    markerType: "ellipse",
    markerWidth: 5,
    markerHeight: 5,
  },
});
layer.addGeometry(point);

const uiMarker = new maptalks.ui.UIMarker(center, {
  content: '<div class="text_marker">maptalks</div>',
});
uiMarker.addTo(map);

function getEle(selector) {
  if (document.querySelector) {
    return document.querySelector(selector);
  }
  return document.getElementById(selector.substring(1, Infinity));
}

function on(ele, type, hanlder) {
  ele.addEventListener(type, hanlder);
}

on(getEle("#horizontalAlignment"), "change", function () {
  uiMarker.options.horizontalAlignment = this.value;
});

on(getEle("#verticalAlignment"), "change", function () {
  uiMarker.options.verticalAlignment = this.value;
});
```
