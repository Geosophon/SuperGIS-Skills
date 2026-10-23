# vector/polygonlayer/add-multi-polygon

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/polygonlayer/add-multi-polygon/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.PolygonLayer("polygon");

const multiPolygon = new maptalks.MultiPolygon(
  [
    [
      [
        [-0.131049, 51.503568],
        [-0.107049, 51.503568],
        [-0.107049, 51.501568],
        [-0.131049, 51.501568],
      ],
    ],
    [
      [
        [-0.131049, 51.498568],
        [-0.107049, 51.498568],
        [-0.107049, 51.496568],
        [-0.131049, 51.496568],
      ],
    ],
    [
      [
        [-0.131049, 51.493568],
        [-0.107049, 51.493568],
        [-0.107049, 51.491568],
        [-0.131049, 51.491568],
      ],
    ],
  ],
  {
    visible: true,
    editable: true,
    cursor: "pointer",
    shadowBlur: 0,
    shadowColor: "black",
    draggable: false,
    dragShadow: false, // display a shadow during dragging
    drawOnAxis: null, // force dragging stick on a axis, can be: x, y
    symbol: {
      lineColor: "#34495e",
      lineWidth: 2,
      polygonFill: "rgb(135,196,240)",
      polygonOpacity: 0.6,
    },
  }
).addTo(layer);

const groupLayer = new maptalks.GroupGLLayer("group", [layer]);
groupLayer.addTo(map);
```
