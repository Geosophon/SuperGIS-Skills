# basic/style/symbol-by-zoom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/symbol-by-zoom/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">Size changes with zoom</div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 14,
  maxZoom: 14,
  minZoom: 7,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

// based on function-type v0.18.0 plus support of identity
// https://www.mapbox.com/mapbox-gl-js/style-spec/#types-function
const marker = new maptalks.Marker([-0.113049, 51.49856], {
  symbol: [
    {
      markerType: "ellipse",
      markerWidth: {
        stops: [
          [7, 5],
          [14, 200],
        ],
      },
      markerHeight: {
        stops: [
          [7, 5],
          [14, 200],
        ],
      },
      markerFill: "#18987f",
      markerFillOpacity: 0.6,
      markerLineColor: "#34495e",
      markerLineWidth: 5,
    },
    {
      textFaceName: "sans-serif",
      textName: "MapTalks",
      textFill: "#fff",
      textSize: {
        stops: [
          [7, 2],
          [14, 30],
        ],
      },
    },
  ],
}).addTo(layer);
```
