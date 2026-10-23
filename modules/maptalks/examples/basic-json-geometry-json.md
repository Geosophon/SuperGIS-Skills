# basic/json/geometry-json

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/json/geometry-json/index.html`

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
  layers: [new maptalks.VectorLayer("v")],
});

const marker = new maptalks.Marker(c);
const rect = new maptalks.Rectangle(c, 1000, 800);
map.getLayer("v").addGeometry(marker, rect);

const map1 = new maptalks.Map("map1", {
  center: c,
  zoom: 13,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});
const newLayer = new maptalks.VectorLayer("v").addTo(map1);
// copy geometry by JSON
maptalks.Geometry.fromJSON(rect.toJSON()).addTo(newLayer);
```
