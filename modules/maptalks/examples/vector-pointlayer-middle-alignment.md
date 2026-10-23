# vector/pointlayer/middle-alignment

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/middle-alignment/index.html`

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

const center = map.getCenter();

const pointLayer = new maptalks.PointLayer("point");

const marker1 = new maptalks.Marker(center.add(0.01, 0), {
  symbol: {
    textName: "m1",
    textSize: 18,
    markerFile: "{res}/markers/m4.png",
    markerHorizontalAlignment: "middle",
    markerVerticalAlignment: "middle",
    markerHeight: 80,
    markerWidth: 80,
  },
}).addTo(pointLayer);

const marker2 = new maptalks.Marker(center.add(-0.01, 0), {
  symbol: {
    textName: "m2",
    textSize: 18,
    markerFile: "{res}/markers/m5.png",
    markerHorizontalAlignment: "middle",
    markerVerticalAlignment: "middle",
    markerHeight: 80,
    markerWidth: 80,
  },
}).addTo(pointLayer);

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);
```
