# vector/polygonlayer/geometry-json

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/polygonlayer/geometry-json/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="map1"></div>
```

## 脚本

```js
const c = [-0.113049, 51.498568];
const map = new maptalks.Map("map", {
  center: c,
  zoom: 13,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const map1 = new maptalks.Map("map1", {
  center: c,
  zoom: 13,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.PolygonLayer("polygon");

const polygon = new maptalks.Polygon(
  [
    [
      [-0.131049, 51.498568],
      [-0.107049, 51.498568],
      [-0.107049, 51.493568],
      [-0.131049, 51.493568],
      [-0.131049, 51.498568],
    ],
  ],
  {
    symbol: {
      polygonFill: "rgb(135,196,240)",
      polygonOpacity: 1,
      lineColor: "#1bbc9b",
      lineWidth: 6,
    },
  }
).addTo(layer);

const groupLayer = new maptalks.GroupGLLayer("group", [layer]);
groupLayer.addTo(map);

const layer1 = new maptalks.PolygonLayer("polygon1");
maptalks.Geometry.fromJSON(polygon.toJSON()).addTo(layer1);
const groupLayer1 = new maptalks.GroupGLLayer("group1", [layer1]);
groupLayer1.addTo(map1);
```
