# basic/map/panning

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/panning/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
  layers: [new maptalks.VectorLayer("v")],
});

function up() {
  map.panBy([0, -200]);
}

function down() {
  map.panBy([0, 200]);
}

function left() {
  map.panBy([-200, 0]);
}

function right() {
  map.panBy([200, 0]);
}

function toCoordinate() {
  const symbol = {
    markerType: "x",
    markerLineColor: "#f00",
    markerLineWidth: 4,
    markerWidth: 20,
    markerHeight: 20,
  };
  const coordinate = map.getCenter().add(0.008, 0.008);
  map
    .getLayer("v")
    .clear()
    .addGeometry(new maptalks.Marker(coordinate, { symbol: symbol }));
  map.panTo(coordinate);
}

const toolbar = new maptalks.control.Toolbar({
  items: [
    {
      item: "↑",
      click: up,
    },
    {
      item: "↓",
      click: down,
    },
    {
      item: "←",
      click: left,
    },
    {
      item: "→",
      click: right,
    },
    {
      item: "pan to",
      click: toCoordinate,
    },
  ],
}).addTo(map);
```
