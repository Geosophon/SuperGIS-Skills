# basic/geometry/collection

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/geometry/collection/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const c = new maptalks.Coordinate(-0.113049, 51.498568);
const map = new maptalks.Map("map", {
  center: c,
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const marker = new maptalks.Marker(c.add(-0.018, 0.007), {
  symbol: {
    textFaceName: "sans-serif",
    textName: "MapTalks",
    textFill: "#34495e",
    textHorizontalAlignment: "right",
    textSize: 40,
  },
});
const line = new maptalks.LineString(
  [c.add(-0.018, 0.005), c.add(0.006, 0.005)],
  {
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 3,
    },
  }
);
const polygon = new maptalks.Polygon(
  [
    c.add(-0.018, 0.004),
    c.add(0.006, 0.004),
    c.add(0.006, -0.001),
    c.add(-0.018, -0.001),
    c.add(-0.018, 0.004),
  ],
  {
    symbol: {
      lineColor: "#34495e",
      lineWidth: 2,
      polygonFill: "rgb(135,196,240)",
      polygonOpacity: 0.6,
    },
  }
);

const collection = new maptalks.GeometryCollection([marker, line, polygon]);

new maptalks.VectorLayer("vector", collection).addTo(map);
```
