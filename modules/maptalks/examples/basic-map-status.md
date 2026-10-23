# basic/map/status

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/status/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="status"></div>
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
});

map.on("zoomend moving moveend", getStatus);

getStatus();

function getStatus() {
  const extent = map.getExtent(),
    ex = [
      "{",
      "xmin:" + extent.xmin.toFixed(5),
      ", ymin:" + extent.ymin.toFixed(5),
      ", xmax:" + extent.xmax.toFixed(5),
      ", ymax:" + extent.xmax.toFixed(5),
      "}",
    ].join("");
  const center = map.getCenter();
  const mapStatus = [
    "Center : [" + [center.x.toFixed(5), center.y.toFixed(5)].join() + "]",
    "Extent : " + ex,
    "Size : " + map.getSize().toArray().join(),
    "Zoom : " + map.getZoom(),
    "MinZoom : " + map.getMinZoom(),
    "MaxZoom : " + map.getMaxZoom(),
    "Projection : " + map.getProjection().code,
  ];

  document.getElementById("status").innerHTML =
    "<div>" + mapStatus.join("<br>") + "</div>";
}
```
