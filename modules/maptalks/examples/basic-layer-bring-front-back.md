# basic/layer/bring-front-back

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/bring-front-back/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:bringToFront();">Bring layer 1 to front</a
  ><a href="javascript:sendToBack();">Send layer 1 to back</a>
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
  layers: [new maptalks.VectorLayer("1"), new maptalks.VectorLayer("2")],
});

function bringToFront() {
  // bringToFront
  map.getLayer("1").bringToFront();
}

function sendToBack() {
  // bringToBack
  map.getLayer("1").bringToBack();
}

const rect2 = new maptalks.Rectangle(
  map.getCenter().add(-0.02, 0),
  1600,
  1000,
  {
    symbol: [
      {
        lineColor: "#34495e",
        lineWidth: 3,
        polygonFill: "#1bbc9b",
        polygonOpacity: 1,
      },
      {
        textName: "Layer 2",
        textWeight: "bold",
        textSize: 30,
        textFill: "#fff",
      },
    ],
  }
);

map.getLayer("2").addGeometry(rect2);

const rect1 = rect2
  .copy()
  .translate([0.006, 0.006])
  .updateSymbol([{ polygonFill: "rgb(216,115,149)" }, { textName: "Layer 1" }]);

map.getLayer("1").addGeometry(rect1);
```
