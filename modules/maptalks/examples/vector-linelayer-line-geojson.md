# vector/linelayer/line-geojson

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/linelayer/line-geojson/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="info"></div>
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
});

const lineLayer = new maptalks.LineStringLayer("linelayer").addTo(map);
const line = new maptalks.LineString(
  [
    [-0.131049, 51.498968],
    [-0.107049, 51.498968],
    [-0.107049, 51.483968],
  ],
  {
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 3,
    },
  }
).addTo(lineLayer);

document.getElementById("info").innerHTML = JSON.stringify(line.toGeoJSON());
```
