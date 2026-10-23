# basic/style/polygon-symbol

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/polygon-symbol/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 13,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

const rect = new maptalks.Rectangle([-0.143049, 51.50856], 4250, 3000, {
  symbol: {
    polygonFill: "rgb(135,196,240)",
    polygonOpacity: 1,
    lineColor: "#1bbc9b",
    lineWidth: 6,
    lineJoin: "round", // miter, round, bevel
    lineCap: "round", // butt, round, square
    lineDasharray: null, // dasharray, e.g. [10, 5, 5]
    lineOpacity: 1,
  },
}).addTo(layer);
```
