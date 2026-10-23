# vector/linelayer/geojson-line

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/linelayer/geojson-line/index.html`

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

const lineLayer = new maptalks.LineStringLayer("linelayer");

const json = {
  type: "Feature",
  geometry: {
    type: "LineString",
    coordinates: [
      [-0.131049, 51.498568],
      [-0.107049, 51.498568],
    ],
  },
  properties: {
    name: "LineString",
  },
};
const line = maptalks.GeoJSON.toGeometry(json).addTo(lineLayer);
line.updateSymbol({
  lineColor: "#f00",
  lineWidth: 5,
});

const groupLayer = new maptalks.GroupGLLayer("group", [lineLayer]).addTo(map);
```
