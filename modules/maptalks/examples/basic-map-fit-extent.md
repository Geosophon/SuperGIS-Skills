# basic/map/fit-extent

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/fit-extent/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane"><a href="javascript:fitExtent();">Fit to extent</a></div>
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
  layers: [new maptalks.VectorLayer("v")],
});

const center = map.getCenter();
const polygon = new maptalks.Polygon(
  [
    center.add(-0.005, 0.005),
    center.add(0.005, 0.005),
    center.add(0.005, -0.005),
    center.add(-0.005, -0.005),
  ],
  {
    symbol: {
      polygonFill: "#fff",
      polygonOpacity: 0.5,
    },
  }
);
map.getLayer("v").addGeometry(polygon);

function fitExtent() {
  // fit map's extent to polygon's
  // 0 is the zoom offset
  map.fitExtent(polygon.getExtent(), 0);
}
```
