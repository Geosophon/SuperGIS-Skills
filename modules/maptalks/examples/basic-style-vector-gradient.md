# basic/style/vector-gradient

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/vector-gradient/index.html`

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
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

const marker0 = new maptalks.Marker([-0.109049, 51.49856], {
  symbol: {
    markerType: "ellipse",
    markerFill: {
      type: "linear",
      places: [0, 0, 1, 1],
      colorStops: [
        [0.0, "#fff"],
        [0.5, "#fff27e"],
        [1, "#f87e4b"],
      ],
    },
    markerLineWidth: 0,
    markerWidth: 100,
    markerHeight: 100,
  },
}).addTo(layer);

const marker1 = new maptalks.Marker([-0.119049, 51.49856], {
  symbol: {
    markerType: "ellipse",
    markerFill: {
      type: "radial",
      colorStops: [
        [0.0, "rgba(216,115,149,0)"],
        [0.5, "rgba(216,115,149,1)"],
        [1.0, "rgba(216,115,149,1)"],
      ],
    },
    markerLineWidth: 0,
    markerWidth: 100,
    markerHeight: 100,
  },
}).addTo(layer);
```
