# basic/layer/globalcompositeoperation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/globalcompositeoperation/index.html`

## 页面

```html
<div id="map" class="container"></div>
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

// globalCompositeOperation on MDN:
// https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/globalCompositeOperation
const layer = new maptalks.VectorLayer("v", {
  globalCompositeOperation: "difference",
}).addTo(map);

// prepare data
const center = map.getCenter(),
  width = 0.055,
  height = 0.03,
  markers = [],
  colors = ["#f00", "#0f0", "#00f"];
for (let i = 0; i <= 50; i++) {
  const x = center.x + (Math.random() - 0.5) * width * 0.5;
  const y = center.y + (Math.random() - 0.5) * height * 0.5;
  const color = colors[Math.floor(Math.random() * 3)];
  markers.push(
    new maptalks.Marker([x, y], {
      symbol: {
        markerType: "ellipse",
        markerFill: color,
        markerFillOpacity: 1,
        markerLineWidth: 1,
        markerLineColor: color,
        markerWidth: 70,
        markerHeight: 70,
      },
    })
  );
}
layer.addGeometry(markers);
```
