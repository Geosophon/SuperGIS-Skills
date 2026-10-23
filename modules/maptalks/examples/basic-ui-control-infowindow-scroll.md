# basic/ui-control/infowindow-scroll

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/infowindow-scroll/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const baseLayer = new maptalks.TileLayer("base", {
  urlTemplate: "{urlTemplate}",
  subdomains: ["a", "b", "c", "d"],
  attribution: "{attribution}",
});

const map = new maptalks.Map("map", {
  center: [114.26012989831725, 30.616193225646924],
  zoom: 18,
  pitch: 60,
  attribution: true,
  zoomControl: true,
  baseLayer: baseLayer,
});

const layer = new maptalks.VectorLayer("layer", {}).addTo(map);
const point = new maptalks.Marker(map.getCenter());
layer.addGeometry(point);
point.setInfoWindow({
  title: "hello maptalks",
  content:
    '<div class="info-content"><video controls width="450" height="300" src="https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4"></video></div>',
});
point.openInfoWindow();
```
