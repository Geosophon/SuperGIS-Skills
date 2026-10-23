# vector/pointlayer/set-style

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/set-style/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:setStyle();">set style</a>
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

const pointLayer = new maptalks.PointLayer("point");
pointLayer.setStyle([
  {
    filter: true,
    symbol: {
      textFaceName: "sans-serif",
      textName: "MapTalks",
      textFill: "#22be9e",
      textSize: 40,
    },
  },
]);

const marker = new maptalks.MultiPoint([
  [-0.131049, 51.499568],
  [-0.097049, 51.499568],
  [-0.097049, 51.495568],
  [-0.131049, 51.495568],
]).addTo(pointLayer);

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);

function setStyle() {
  pointLayer.setStyle([
    {
      filter: true,
      symbol: {
        textFaceName: "sans-serif",
        textName: "Style",
        textFill: "#f00",
        textSize: 40,
      },
    },
  ]);
}
```
