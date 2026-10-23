# basic/animation/geometry-anim

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/animation/geometry-anim/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane"><a href="javascript:replay();">Replay</a></div>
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

const layer = new maptalks.VectorLayer("vector", {
  forceRenderOnMoving: true,
}).addTo(map);
const marker = new maptalks.Marker(map.getCenter()).addTo(layer);

const start = map.getCenter(),
  // offset from line start to line end.
  offset = getOffset(),
  end = start.add(offset);

const arrow = new maptalks.LineString([start, end], {
  id: "arrow",
  arrowStyle: "classic",
  arrowPlacement: "vertex-last",
}).addTo(layer);

replay();

function replay() {
  marker.setCoordinates(start);
  marker.bringToFront().animate(
    {
      //animation translate distance
      translate: [offset["x"], offset["y"]],
    },
    {
      duration: 2000,
      //let map focus on the marker
      focus: true,
    }
  );
}

function getOffset() {
  const center = map.getCenter();
  const extent = map.getExtent();
  marker.setCoordinates(center);
  return extent
    .getMax()
    .sub(map.getCenter())
    .multi(1 / 2);
}
```
