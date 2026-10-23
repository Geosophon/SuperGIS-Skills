# vector/pointlayer/multi-image-marker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/multi-image-marker/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-74.00912099912109, 40.71107610933129],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const pointLayer = new maptalks.PointLayer("point");

const marker = new maptalks.Marker([-74.00912099912109, 40.71107610933129], {
  symbol: [
    {
      markerFile: "{res}/markers/avatar.jpg",
      markerWidth: 32,
      markerHeight: 32,
      markerDy: 8,
    },
    {
      markerFile: "{res}/markers/marker.png",
      markerWidth: 45,
      markerHeight: 60,
      markerDx: 0,
      markerDy: 0,
      markerOpacity: 1,
      markerHorizontalAlignment: "middle",
      markerVerticalAlignment: "middle",
    }
  ],
}).addTo(pointLayer);

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);
```
