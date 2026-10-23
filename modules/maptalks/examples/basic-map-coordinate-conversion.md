# basic/map/coordinate-conversion

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/coordinate-conversion/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="coordinate"></div>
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

map.on("moving moveend zoomend", update);

update();

function update() {
  const projection = map.getProjection();
  const center = map.getCenter(),
    prj = projection.project(center),
    containerPoint = map.coordinateToContainerPoint(center).round();

  document.getElementById("coordinate").innerHTML =
    "<div>" +
    [
      "Center : [" + center.x.toFixed(5) + ", " + center.y.toFixed(5) + "]",
      "Projected Coordinate : [" +
        prj.x.toFixed(5) +
        ", " +
        prj.y.toFixed(5) +
        "]",
      "ContainerPoint is the screen position in px from northwest of the map container.",
      "ContainerPoint : [" + containerPoint.x + ", " + containerPoint.y + "]",
    ].join("<br>") +
    "</div>";
}
```
