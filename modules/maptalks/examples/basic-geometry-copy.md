# basic/geometry/copy

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/geometry/copy/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:copy();">Copy</a><a href="javascript:clear();">Clear</a>
</div>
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
const copyLayer = new maptalks.VectorLayer("copy").addTo(map);

const rect = new maptalks.Rectangle([-0.121049, 51.50656], 800, 600, {
  symbol: {
    lineColor: "#fff",
    lineWidth: 2,
    polygonFill: "rgb(216,115,149)",
    polygonOpacity: 0.7,
  },
}).addTo(layer);

const counter = 1;
function copy() {
  // copy with translation of [0.003, -0.003]
  rect
    .copy()
    .translate(0.003 * counter, -0.003 * counter)
    .addTo(copyLayer);
  counter++;
}

function clear() {
  counter = 1;
  copyLayer.clear();
}
```
