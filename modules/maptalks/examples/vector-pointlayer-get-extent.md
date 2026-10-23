# vector/pointlayer/get-extent

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/get-extent/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="info"></div>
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

const marker = new maptalks.MultiPoint(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
    [-0.107049, 51.493568],
    [-0.131049, 51.493568],
    [-0.131049, 51.498568],
  ],
  {
    symbol: {
      textFaceName: "sans-serif",
      textName: "MapTalks",
      textFill: "#22be9e",
      textSize: 40,
    },
  }
).addTo(pointLayer);

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);

const extent = pointLayer.getExtent();
const ex = [
  "{ ",
  "xmin:" + extent.xmin.toFixed(5),
  ", ymin:" + extent.ymin.toFixed(5),
  ", xmax:" + extent.xmax.toFixed(5),
  ", ymax:" + extent.xmax.toFixed(5),
  " }",
].join("");
document.querySelector(".info").innerHTML = "<div>" + ex + "</div>";
```
