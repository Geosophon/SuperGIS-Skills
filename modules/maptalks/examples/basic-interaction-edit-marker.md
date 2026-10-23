# basic/interaction/edit-marker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/edit-marker/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:startEdit();">Start edit</a
  ><a href="javascript:endEdit();">End edit</a>
</div>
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

const point = new maptalks.Marker([-0.113049, 51.498568], {
  visible: true,
  editable: true,
  cursor: "pointer",
  shadowBlur: 0,
  shadowColor: "black",
  draggable: false,
  dragShadow: false, // display a shadow during dragging
  drawOnAxis: null, // force dragging stick on a axis, can be: x, y
  symbol: {
    markerType: "ellipse",
    markerWidth: 40,
    markerHeight: 40,
    markerFill: "rgb(216,115,149)",
    markerLineColo: "#fff",
  },
});

new maptalks.VectorLayer("vector", point).addTo(map);

startEdit();

function startEdit() {
  point.startEdit();
}

function endEdit() {
  point.endEdit();
}
```
