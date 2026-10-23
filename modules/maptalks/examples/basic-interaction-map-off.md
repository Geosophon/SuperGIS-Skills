# basic/interaction/map-off

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/map-off/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">Interaction disabled</div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  draggable: false, //disable drag
  dragPan: false, //disable drag panning
  dragRotate: false, //disable drag rotation
  dragPitch: false, //disable drag pitch
  scrollWheelZoom: false, //disable wheel zoom
  touchZoom: false, //disable touchzoom
  doubleClickZoom: false, //disable doubleclick zoom
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});
```
