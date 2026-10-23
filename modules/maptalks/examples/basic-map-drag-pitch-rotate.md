# basic/map/drag-pitch-rotate

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/drag-pitch-rotate/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  Drag with Ctrl + left mouse or right mouse to tilt and rotate map
</div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  // allow map to drag pitching, true by default
  dragPitch: true,
  // allow map to drag rotating, true by default
  dragRotate: true,
  // enable map to drag pitching and rotating at the same time, false by default
  dragRotatePitch: true,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
  layers: [new maptalks.VectorLayer("v")],
});
```
