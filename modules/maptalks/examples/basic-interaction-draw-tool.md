# basic/interaction/draw-tool

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/draw-tool/index.html`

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

const layer = new maptalks.VectorLayer("vector").addTo(map);

const drawTool = new maptalks.DrawTool({
  mode: "Point",
})
  .addTo(map)
  .disable();

drawTool.on("drawend", function (param) {
  console.info(param.geometry);
  layer.addGeometry(param.geometry);
});

const items = [
  "Point",
  "LineString",
  "Polygon",
  "Circle",
  "Ellipse",
  "Rectangle",
  "FreeHandLineString",
  "FreeHandPolygon",
].map(function (value) {
  return {
    item: value,
    click: function () {
      drawTool.setMode(value).enable();
    },
  };
});

const toolbar = new maptalks.control.Toolbar({
  items: [
    {
      item: "Shape",
      children: items,
    },
    {
      item: "Disable",
      click: function () {
        drawTool.disable();
      },
    },
    {
      item: "Clear",
      click: function () {
        layer.clear();
      },
    },
  ],
}).addTo(map);
```
