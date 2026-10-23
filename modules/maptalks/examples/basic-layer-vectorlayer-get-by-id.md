# basic/layer/vectorlayer-get-by-id

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/vectorlayer-get-by-id/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:get100();">Get ID of 100</a
  ><a href="javascript:get200();">Get ID of 200</a>
</div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [121.4854, 31.2285],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

// get id of 100
function get100() {
  getById(100);
}

// get id of 200
function get200() {
  getById(200);
}

function getById(id) {
  layer.getGeometryById(id).updateSymbol([{ polygonFill: "#f00" }]);
}

for (let i = 0; i < 3; i++) {
  new maptalks.Polygon(
    [
      [121.455542 + 0.02 * i, 31.233812],
      [121.468542 + 0.02 * i, 31.233812],
      [121.468542 + 0.02 * i, 31.222812],
      [121.455542 + 0.02 * i, 31.222812],
    ],
    {
      id: (i + 1) * 100,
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
