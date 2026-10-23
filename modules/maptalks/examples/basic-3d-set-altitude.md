# basic/3d/set-altitude

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/3d/set-altitude/index.html`

## 页面

```html
<div class="panel">
  <div class="item">
    <label>altitude</label>
    <input type="range" id="altitude" min="0" max="100" step="1" value="0" />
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

const offset = 0.001;
const center = map.getCenter();
let c1 = center.add(-offset, 0);
let c2 = center.add(offset, 0);

let c3 = center.add(offset / 2, offset / 2);

let c11 = c1.add(0, offset);
let c22 = c2.add(0, offset);

c1 = c1.toArray();
c2 = c2.toArray();
c3 = c3.toArray();
c11 = c11.toArray();
c22 = c22.toArray();

const layer = new maptalks.VectorLayer("layer", {
  enableAltitude: true,
}).addTo(map);

const polygon = new maptalks.Polygon([[c11, c22, c3]]);
layer.addGeometry(polygon);
const line = new maptalks.LineString([c1, c2]);
layer.addGeometry(line);

const point = new maptalks.Marker(c1);
layer.addGeometry(point);

const uiMarker = new maptalks.ui.UIMarker(c2, {
  content: '<div class="text-marker">maptalks</div>',
  verticalAlignment: "top",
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

on(getEle("#altitude"), "change", (e) => {
  [point, uiMarker, line, polygon].forEach((geo) => {
    geo.setAltitude(parseFloat(e.target.value));
  });
});
```
