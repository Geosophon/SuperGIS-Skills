# basic/style/line-marker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/line-marker/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [2.3039431874999536, 50.97239313116968],
  zoom: 7,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

const line = new maptalks.LineString(
  [
    [4.460010082031204, 50.41204897711654],
    [3.7129397695312036, 51.05869036408862],
    [3.2295413320312036, 51.20347195727524],
    [1.0872073476562036, 51.27225609350862],
    [-0.15424773046879636, 51.505353427248],
  ],
  {
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 3,
      lineDasharray: [10, 10],
      markerFile: "{res}/markers/plane.png",
      markerPlacement: "vertex", // vertex, point, vertex-first, vertex-last, center
      markerVerticalAlignment: "middle",
      markerWidth: 30,
      markerHeight: 30,
    },
  }
).addTo(layer);
```
