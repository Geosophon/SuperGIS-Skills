# basic/style/line-dasharray

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/line-dasharray/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const c = new maptalks.Coordinate(-0.113049, 51.49856);
const map = new maptalks.Map("map", {
  center: c,
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

const line = new maptalks.LineString([c.sub(0.01, 0), c], {
  symbol: [
    {
      lineColor: "#fff",
      lineWidth: 10,
    },
    {
      lineColor: "#000",
      lineWidth: 8,
      lineDasharray: [10, 5, 10, 5],
    },
  ],
}).addTo(layer);
```
