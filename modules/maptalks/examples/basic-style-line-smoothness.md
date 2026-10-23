# basic/style/line-smoothness

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/line-smoothness/index.html`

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

// background red polygon
new maptalks.Polygon(
  [
    c.add(-0.0302, 0.0081),
    c.add(-0.0369, 0.0069),
    c.add(-0.0469, 0.0032),
    c.add(-0.0414, -0.003),
    c.add(-0.0378, -0.008),
    c.add(-0.032, -0.009),
  ],
  {
    symbol: {
      lineColor: "#f00",
      shadowBlur: 10,
      shadowOffsetX: 10,
      shadowOffsetY: 10,
    },
  }
).addTo(layer);

new maptalks.Polygon(
  [
    c.add(-0.0302, 0.0081),
    c.add(-0.0369, 0.0069),
    c.add(-0.0469, 0.0032),
    c.add(-0.0414, -0.003),
    c.add(-0.0378, -0.008),
    c.add(-0.032, -0.009),
  ],
  {
    smoothness: 0.5,
    symbol: getSymbol(),
  }
).addTo(layer);

// background red line
new maptalks.LineString(
  [
    c.add(-0.0202, 0.0081),
    c.add(-0.0269, 0.0069),
    c.add(-0.0369, 0.0032),
    c.add(-0.0314, -0.003),
    c.add(-0.0278, -0.008),
    c.add(-0.022, -0.009),
  ],
  {
    symbol: {
      lineColor: "#f00",
      shadowBlur: 10,
      shadowOffsetX: 10,
      shadowOffsetY: 10,
    },
  }
)
  .translate(0.04, 0)
  .addTo(layer);

new maptalks.LineString(
  [
    c.add(-0.0202, 0.0081),
    c.add(-0.0269, 0.0069),
    c.add(-0.0369, 0.0032),
    c.add(-0.0314, -0.003),
    c.add(-0.0278, -0.008),
    c.add(-0.022, -0.009),
  ],
  {
    smoothness: 0.5,
    symbol: getSymbol(),
  }
)
  .translate(0.04, 0)
  .addTo(layer);

function getSymbol() {
  return [
    {
      lineColor: "#34495e",
      lineWidth: 3,
    },
    {
      markerType: "ellipse",
      markerWidth: 8,
      markerHeight: 8,
      markerFill: "#f00",
      markerPlacement: "vertex",
    },
  ];
}
```
