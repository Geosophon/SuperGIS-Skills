# basic/interaction/edit-rectangle-circle-ellipse

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/edit-rectangle-circle-ellipse/index.html`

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

const center = map.getCenter();

const rectangle = new maptalks.Rectangle(center.add(-0.018, 0.012), 800, 700, {
  symbol: {
    lineColor: "#34495e",
    lineWidth: 2,
    polygonFill: "#34495e",
    polygonOpacity: 0.4,
  },
});
const circle = new maptalks.Circle(center.add(0.002, 0.008), 500, {
  symbol: {
    lineColor: "#34495e",
    lineWidth: 2,
    polygonFill: "#1bbc9b",
    polygonOpacity: 0.4,
  },
});

const ellipse = new maptalks.Ellipse(center.add(0.003, -0.005), 1000, 600, {
  symbol: {
    lineColor: "#34495e",
    lineWidth: 2,
    polygonFill: "rgb(216,115,149)",
    polygonOpacity: 0.4,
  },
});

new maptalks.VectorLayer("vector")
  .addGeometry([rectangle, circle, ellipse])
  .addTo(map);

startEdit();

function startEdit() {
  rectangle.startEdit();
  circle.startEdit();
  ellipse.startEdit();
}

function endEdit() {
  rectangle.endEdit();
  circle.endEdit();
  ellipse.endEdit();
}
```
