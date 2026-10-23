# basic/3d/line-altitude

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/3d/line-altitude/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.503568],
  zoom: 14,
  pitch: 56,
  bearing: 30,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

// line with one altitude
const line1 = new maptalks.LineString(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
    [-0.093049, 51.498568],
  ],
  {
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 3,
      textName: "{altitude}",
      textPlacement: "vertex",
    },
    properties: {
      altitude: 200, //altitude for all vertexes
    },
  }
);

// line with seperate alitutdes
const line2 = new maptalks.LineString(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
    [-0.093049, 51.498568],
  ],
  {
    properties: {
      altitude: [400, 600, 1200], //seperate altitude for each vertex
    },
    symbol: {
      lineColor: "rgb(135,196,240)",
      lineWidth: 3,
      textName: "{altitude}",
      textPlacement: "vertex",
    },
  }
);

// line without alitutde
const line0 = new maptalks.LineString(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
    [-0.093049, 51.498568],
  ],
  {
    symbol: {
      lineColor: "#000",
      lineDasharray: [10, 5, 5],
      lineWidth: 3,
      textName: "0",
      textPlacement: "vertex",
    },
  }
);

new maptalks.VectorLayer("vector", [line0, line1, line2], {
  enableAltitude: true,
}).addTo(map);
```
