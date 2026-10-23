# vector/pointlayer/symbol-by-prop

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/symbol-by-prop/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
  zoomControl: true,
});

const c = map.getCenter();

const pointLayer = new maptalks.PointLayer("point");

const symbol = {
  markerType: "ellipse",
  markerFill: "rgb(216,115,149)",
  markerFillOpacity: {
    property: "heat",
    type: "identity",
  },
  markerLineWidth: 0,
  markerLineOpacity: 1,
  markerWidth: 40,
  markerHeight: 40,
};

const marker1 = new maptalks.Marker(c.sub(0.02, 0), {
  symbol: symbol,
  properties: {
    heat: 1,
  },
}).addTo(pointLayer);

const marker2 = new maptalks.Marker(c.add(0.02, 0), {
  symbol: symbol,
  properties: {
    heat: 0.7,
  },
}).addTo(pointLayer);

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);
```
