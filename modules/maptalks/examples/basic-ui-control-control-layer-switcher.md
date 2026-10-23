# basic/ui-control/control-layer-switcher

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/control-layer-switcher/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  layerSwitcherControl: {
    position: "top-right",
    // title of base layers
    baseTitle: "Base Layers",
    // title of layers
    overlayTitle: "Layers",
    // layers you don't want to manage with layer switcher
    excludeLayers: [],
    // css class of container element, maptalks-layer-switcher by default
    containerClass: "maptalks-layer-switcher",
  },
  baseLayer: new maptalks.GroupTileLayer("Base TileLayer", [
    new maptalks.TileLayer("Carto light", {
      urlTemplate:
        "https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}.png",
      subdomains: ["a", "b", "c", "d"],
    }),
    new maptalks.TileLayer("Carto dark", {
      visible: false,
      urlTemplate: "https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}.png",
      subdomains: ["a", "b", "c", "d"],
    }),
  ]),
});

const layer = new maptalks.VectorLayer("Vector Markers", [
  new maptalks.Marker(map.getCenter().add(0.01, 0.006)),
  new maptalks.Marker(map.getCenter().add(0.01, 0)),
  new maptalks.Marker(map.getCenter().add(0.01, -0.006)),
]);
layer.addTo(map);

const layer2 = new maptalks.VectorLayer(
  "Circle Markers",
  [
    new maptalks.Marker(map.getCenter().add(-0.01, 0.006)),
    new maptalks.Marker(map.getCenter().add(-0.01, 0)),
    new maptalks.Marker(map.getCenter().add(-0.01, -0.006)),
  ],
  {
    style: [
      {
        filter: true,
        symbol: {
          markerType: "ellipse",
          markerWidth: 20,
          markerHeight: 20,
          markerFill: "#f00",
          markerLineWidth: 2,
        },
      },
    ],
  }
);
layer2.addTo(map);
```
