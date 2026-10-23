# basic/layer/vectorlayer-style

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/vectorlayer-style/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:styleLayer();">Set style to layer</a>
</div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    baseLayerRenderer: "dom",
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector")
  .setStyle({
    filter: ["count", ">=", 0],
    symbol: getSymbol("#747474"),
  })
  .addTo(map);

// set style to layer
function styleLayer() {
  layer.setStyle([
    {
      filter: ["==", "count", 100],
      symbol: getSymbol("#1bbc9b"),
    },
    {
      filter: ["==", "count", 200],
      symbol: getSymbol("rgb(216,115,149)"),
    },
    {
      filter: ["==", "count", 300],
      symbol: getSymbol("rgb(135,196,240)"),
    },
  ]);
}

// prepare data
for (let i = 0; i < 3; i++) {
  new maptalks.Polygon(
    [
      [-0.123049 + 0.02 * i, 51.503568],
      [-0.136049 + 0.02 * i, 51.503568],
      [-0.136049 + 0.02 * i, 51.488568],
      [-0.123049 + 0.02 * i, 51.488568],
    ],
    {
      properties: {
        count: (i + 1) * 100,
      },
    }
  ).addTo(layer);
}

function getSymbol(color) {
  return [
    {
      polygonFill: color,
      polygonOpacity: 0.5,
      lineColor: "#000",
      lineWidth: 2,
    },
    {
      textName: "{count}",
      textSize: 40,
      textFill: "#fff",
    },
  ];
}
```
