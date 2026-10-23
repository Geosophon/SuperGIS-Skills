# basic/interaction/mouse-highlight

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/mouse-highlight/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">move on circles to highlight</div>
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

const layer = new maptalks.VectorLayer("v").addTo(map);

const center = map.getCenter(),
  width = 0.055,
  height = 0.03,
  markers = [];
for (let i = 65; i <= 90; i++) {
  const x = center.x + (Math.random() - 0.5) * width;
  const y = center.y + (Math.random() - 0.5) * height;
  const marker = new maptalks.Marker([x, y], {
    symbol: {
      textName: String.fromCharCode(i),
      textSize: 30,
      textFill: "White",
      markerType: "ellipse",
      markerFill: "#0e595e",
      markerFillOpacity: 0.4,
      markerLineWidth: 2,
      markerLineColor: "white",
      markerWidth: 70,
      markerHeight: 70,
    },
  })
    .on("mouseenter", function (e) {
      // update markerFill to highlight
      e.target.updateSymbol({
        markerFill: "#f00",
      });
    })
    .on("mouseout", function (e) {
      // reset color
      e.target.updateSymbol({
        markerFill: "#0e595e",
      });
    });
  markers.push(marker);
}
layer.addGeometry(markers);
```
