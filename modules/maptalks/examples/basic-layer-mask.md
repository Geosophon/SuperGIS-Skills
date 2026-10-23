# basic/layer/mask

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/layer/mask/index.html`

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

map.on("mousemove", function (e) {
  if (!layer.getMask()) {
    layer.setMask(
      new maptalks.Marker(e.coordinate, {
        symbol: {
          markerType: "ellipse",
          markerWidth: 200,
          markerHeight: 200,
        },
      })
    );
  } else {
    layer.getMask().setCoordinates(e.coordinate);
  }
});

const extent = map.getExtent(),
  min = extent.getMin(),
  w = extent.getWidth(),
  h = extent.getHeight(),
  markers = [];
for (let i = 0; i < 100; i++) {
  markers.push(
    new maptalks.Marker([min.x + Math.random() * w, min.y + Math.random() * h])
  );
}
layer.addGeometry(markers);
```
