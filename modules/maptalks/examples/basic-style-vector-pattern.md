# basic/style/vector-pattern

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/vector-pattern/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 13,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

const c = map.getCenter();

const marker0 = new maptalks.Marker(c.sub(0.02, -0.01), {
  symbol: {
    markerType: "ellipse",
    markerFillPatternFile: "{res}/patterns/fill-pattern.png",
    markerLineColor: "#fff",
    markerWidth: 120,
    markerHeight: 120,
  },
}).addTo(layer);

const marker1 = new maptalks.Marker(c.sub(0.015, 0.01), {
  symbol: {
    markerType: "triangle",
    markerFillPatternFile: "{res}/patterns/fill-pattern.png",
    markerLineColor: "#fff",
    markerWidth: 120,
    markerHeight: 120,
  },
}).addTo(layer);

const marker2 = new maptalks.Marker(c, {
  symbol: {
    markerType: "square",
    markerFillPatternFile: "{res}/patterns/fill-pattern.png",
    markerLineColor: "#fff",
    markerWidth: 120,
    markerHeight: 120,
  },
}).addTo(layer);

const marker3 = new maptalks.Marker(c.add(0.015, 0), {
  symbol: {
    markerType: "diamond",
    markerFillPatternFile: "{res}/patterns/fill-pattern.png",
    markerLineColor: "#fff",
    markerWidth: 120,
    markerHeight: 120,
  },
}).addTo(layer);
```
