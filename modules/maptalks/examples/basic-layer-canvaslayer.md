# basic/layer/canvaslayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/canvaslayer/index.html`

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

const canvasLayer = new maptalks.CanvasLayer("c", {
  forceRenderOnMoving: true,
  forceRenderOnZooming: true,
});

canvasLayer.prepareToDraw = function (/* context */) {
  return ["foo", "bar"];
};

// param1 and param2 are prepareToDraw's return values.
canvasLayer.draw = function (context, view, param1, param2) {
  const size = map.getSize();
  const str = param1 + "," + param2;
  context.fillStyle = "#f00";
  context.font = "bolder 50px sans-serif";
  const len = context.measureText(str);
  context.fillText(str, size.width / 2 - len.width / 2, size.height / 2);
  this.completeRender();
};

//draw when map is interacting
canvasLayer.drawOnInteracting = function (context, view, param1, param2) {
  this.draw(context, view, param1, param2);
};

map.addLayer(canvasLayer);
```
