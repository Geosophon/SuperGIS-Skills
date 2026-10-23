# basic/style/line-gradient

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/line-gradient/index.html`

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

const c = map.getCenter();

const line = new maptalks.LineString([c.sub(0.01, 0), c], {
  symbol: {
    // linear gradient
    lineColor: {
      type: "linear",
      colorStops: [
        [0.0, "red"],
        [1 / 4, "orange"],
        [2 / 4, "green"],
        [3 / 4, "aqua"],
        [1.0, "white"],
      ],
    },
    lineWidth: 10,
  },
}).addTo(layer);

const line1 = new maptalks.LineString([c.sub(0.015, 0.005), c.sub(0, 0.005)], {
  symbol: {
    // radial gradient
    lineColor: {
      type: "radial",
      colorStops: [
        [0.0, "red"],
        [1 / 3, "orange"],
        [2 / 3, "green"],
        [1.0, "white"],
      ],
    },
    lineWidth: 10,
  },
}).addTo(layer);
```
