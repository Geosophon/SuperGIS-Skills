# basic/3d/line-draw-altitude

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/3d/line-draw-altitude/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  pitch: 56,
  bearing: 60,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const line = new maptalks.LineString(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
    [-0.101049, 51.498568],
  ],
  {
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 3,
    },
    properties: {
      altitude: [100, 400, 1200],
    },
  }
);

// same line without alitutde
const line0 = new maptalks.LineString(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
  ],
  {
    symbol: {
      lineColor: "#000",
      lineDasharray: [10, 5, 5],
      lineWidth: 3,
    },
  }
);

new maptalks.VectorLayer("vector", [line], {
  enableAltitude: true,
  drawAltitude: {
    polygonFill: "#1bbc9b",
    polygonOpacity: 0.3,
    lineWidth: 0,
  },
}).addTo(map);
```
