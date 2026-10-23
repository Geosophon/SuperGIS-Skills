# basic/3d/marker-altitude

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/3d/marker-altitude/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  pitch: 56,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

// point with altitude
const point = new maptalks.Marker([-0.113049, 51.498568], {
  properties: {
    altitude: 400,
  },
});

// same point without altitude
const point0 = new maptalks.Marker([-0.113049, 51.498568]).updateSymbol({
  markerOpacity: 0.5,
  markerFill: "#bbb",
});

new maptalks.VectorLayer("vector", [point0, point], {
  enableAltitude: true, // enable altitude
  altitudeProperty: "altitude", // altitude property in properties, default by 'altitude'
}).addTo(map);
```
