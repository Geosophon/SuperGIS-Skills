# vector/pointlayer/geometry-json

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/geometry-json/index.html`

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

const pointLayer = new maptalks.PointLayer("point");

const marker = new maptalks.Marker(c, {
  properties: {
    name: "point marker",
  },
}).addTo(pointLayer);

marker.setSymbol({
  textFaceName: "sans-serif",
  textName: "MapTalks",
  textFill: "#34495e",
  textSize: 40,
});

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);

const pointLayer1 = new maptalks.PointLayer("point1");
maptalks.Geometry.fromJSON(marker.toJSON()).addTo(pointLayer1);
const groupLayer1 = new maptalks.GroupGLLayer("group1", [pointLayer1]);
groupLayer1.addTo(map1);
```
