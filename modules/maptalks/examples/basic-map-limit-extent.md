# basic/map/limit-extent

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/limit-extent/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  centerCross: true,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
  layers: [new maptalks.VectorLayer("v")],
});

const extent = map.getExtent();

// set map's max extent to map's extent at zoom 14
map.setMaxExtent(extent);

map.setZoom(map.getZoom() - 2, { animation: false });

map.getLayer("v").addGeometry(
  new maptalks.Polygon(extent.toArray(), {
    symbol: { polygonOpacity: 0, lineWidth: 5 },
  })
);
```
