# basic/map/sync-map

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/sync-map/index.html`

## 页面

```html
<div id="map0"></div>
<div id="map1"></div>
```

## 脚本

```js
const map0 = new maptalks.Map("map0", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  zoomControl: true,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const map1 = new maptalks.Map("map1", {
  center: map0.getCenter(),
  zoom: map0.getZoom(),
  draggable: false, // disable draggble
  scrollWheelZoom: false, // disable scroll wheel zoom
  dblClickZoom: false, // disable doubleclick
  baseLayer: new maptalks.TileLayer("base1", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

map0.on("moving moveend", function (e) {
  map1.setCenter(e.target.getCenter());
});

map0.on("zooming zoomend", function (e) {
  map1.setCenterAndZoom(e.target.getCenter(), e.target.getZoom());
});

map0.on("pitch", function (e) {
  map1.setPitch(e.target.getPitch());
});

map0.on("rotate", function (e) {
  map1.setBearing(e.target.getBearing());
});

new maptalks.control.Toolbar({
  position: "top-right",
  items: [
    {
      item: "move me",
      click: function () {},
    },
  ],
}).addTo(map0);
```
