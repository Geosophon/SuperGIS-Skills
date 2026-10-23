# basic/interaction/mouse-contains

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/mouse-contains/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  Click around the square <br />
  Right click to clear
</div>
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
});

const layer = new maptalks.VectorLayer("v").addTo(map);
const markerLayer = new maptalks.VectorLayer("markers").addTo(map);
// the square
const polygon = new maptalks.Polygon(
  [
    [-0.103049, 51.508568],
    [-0.116049, 51.508568],
    [-0.116049, 51.493568],
    [-0.103049, 51.493568],
  ],
  {
    symbol: {
      lineWidth: 3,
      lineColor: "#223548",
    },
  }
).addTo(layer);

// add markers on map
// set to green if inside the square
// set to red if outside the square
map.on("click", function (e) {
  const marker = new maptalks.Marker(e.coordinate);
  if (polygon.containsPoint(e.containerPoint)) {
    marker.updateSymbol({
      markerFill: "#0e595e",
    });
  }
  marker.addTo(markerLayer);
});

// clear markers when right click
map.on("contextmenu", function () {
  markerLayer.clear();
});
```
