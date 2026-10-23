# basic/layer/vectorlayer-filter

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/vectorlayer-filter/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane"><a href="javascript:filter();">Select >= 200</a></div>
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
  layers: [new maptalks.VectorLayer("v")],
});

const layer = map.getLayer("v");

// select features and update symbol
function filter() {
  layer.filter([">=", "count", 200]).forEach(function (feature) {
    feature.updateSymbol([
      {
        polygonFill: "rgb(216,115,149)",
      },
    ]);
  });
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
      symbol: [
        {
          polygonFill: "#747474",
          polygonOpacity: 0.5,
          lineColor: "#000",
          lineWidth: 2,
        },
        {
          textName: "{count}",
          textSize: 40,
          textFill: "#fff",
        },
      ],
    }
  ).addTo(layer);
}
```
