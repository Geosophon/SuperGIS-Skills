# basic/geometry/rectangle-circle-ellipse-sector

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/geometry/rectangle-circle-ellipse-sector/index.html`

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
});

const center = map.getCenter();

const rectangle = new maptalks.Rectangle(center.add(-0.018, 0.012), 800, 700, {
  symbol: {
    lineColor: "#34495e",
    lineWidth: 2,
    polygonFill: "#34495e",
    polygonOpacity: 0.4,
  },
});
const circle = new maptalks.Circle(center.add(0.002, 0.008), 500, {
  symbol: {
    lineColor: "#34495e",
    lineWidth: 2,
    polygonFill: "#1bbc9b",
    polygonOpacity: 0.4,
  },
});
const sector = new maptalks.Sector(center.add(-0.013, -0.001), 900, 240, 300, {
  symbol: {
    lineColor: "#34495e",
    lineWidth: 2,
    polygonFill: "rgb(135,196,240)",
    polygonOpacity: 0.4,
  },
});

const ellipse = new maptalks.Ellipse(center.add(0.003, -0.005), 1000, 600, {
  symbol: {
    lineColor: "#34495e",
    lineWidth: 2,
    polygonFill: "rgb(216,115,149)",
    polygonOpacity: 0.4,
  },
});

new maptalks.VectorLayer("vector")
  .addGeometry([rectangle, circle, sector, ellipse])
  .addTo(map);
```
