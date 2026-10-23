# basic/geometry/collection-filter

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/geometry/collection-filter/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:filter();">filter "foo == polygon"</a>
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

const point = new maptalks.Marker([-0.113049 - 0.018, 51.498568 + 0.003], {
  symbol: {
    textFaceName: "sans-serif",
    textName: "MapTalks",
    textFill: "#34495e",
    textHorizontalAlignment: "right",
    textSize: 40,
  },
  properties: {
    foo: "marker",
  },
});
const line = new maptalks.LineString(
  [
    [-0.131049, 51.499568],
    [-0.107049, 51.499568],
  ],
  {
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 3,
    },
    properties: {
      foo: "linestring",
    },
  }
);
const polygon = new maptalks.Polygon(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
    [-0.107049, 51.493568],
    [-0.131049, 51.493568],
    [-0.131049, 51.498568],
  ],
  {
    symbol: {
      lineColor: "#34495e",
      lineWidth: 2,
      polygonFill: "rgb(135,196,240)",
      polygonOpacity: 0.6,
    },
    properties: {
      foo: "polygon",
    },
  }
);

const collection = new maptalks.GeometryCollection([line, polygon, point], {
  visible: true,
  editable: true,
  cursor: null,
  shadowBlur: 0,
  shadowColor: "black",
  draggable: false,
  dragShadow: false,
  drawOnAxis: null,
});

new maptalks.VectorLayer("vector", collection).addTo(map);

// filter
function filter() {
  // condition can be a mapbox filter or a function
  const filtered = collection.filter(["==", "foo", "polygon"]);
  filtered.forEach(function (polygon) {
    polygon.updateSymbol({
      polygonFill: "#f00",
    });
  });
}
```
