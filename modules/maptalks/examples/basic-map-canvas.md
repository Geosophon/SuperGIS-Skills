# basic/map/canvas

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/canvas/index.html`

## 页面

```html
<canvas width="600" height="300" id="map" style="border: 1px solid"></canvas>
```

## 脚本

```js
const res =
  (window.devicePixelRatio ||
    window.screen.deviceXDPI / window.screen.logicalXDPI) > 1;
if (res) {
  // retina, see https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio
  const canvas = document.getElementById("map");
  const r = 2;
  canvas.width *= r;
  canvas.height *= r;
  canvas.style.cssText +=
    "width:" +
    Math.round(canvas.width / r) +
    "px;height:" +
    Math.round(canvas.height / r) +
    "px";
}

const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  zoomControl: true, // ignored in a canvas container
  scaleControl: true, // ignored in a canvas container
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});
```
