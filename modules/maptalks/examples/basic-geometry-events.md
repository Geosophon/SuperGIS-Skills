# basic/geometry/events

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/geometry/events/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="events"><div id="events"></div></div>
<div class="pane">
  <a href="javascript:addListen();">Listen</a
  ><a href="javascript:removeListen();">Unlisten</a>
</div>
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

const marker = new maptalks.Marker(map.getCenter(), {
  symbol: [
    {
      markerType: "square",
      markerFill: "rgba(216,115,149,0.8)",
      markerWidth: 120,
      markerHeight: 120,
    },
    {
      textName: "Click\non Me",
      textSize: 18,
    },
  ],
}).addTo(layer);

addListen();

function addListen() {
  // mousemove and touchmove is annoying, so not listening to it.
  marker.on(
    "mousedown mouseup click dblclick contextmenu touchstart touchend",
    onEvent
  );
}
function removeListen() {
  // mousemove and touchmove is annoying, so not listening to it.
  marker.off(
    "mousedown mouseup click dblclick contextmenu touchstart touchend",
    onEvent
  );
}

const events = [];

function onEvent(param) {
  events.push(param);
  let content = "";
  for (let i = events.length - 1; i >= 0; i--) {
    content +=
      events[i].type +
      " on " +
      events[i].coordinate
        .toArray()
        .map(function (c) {
          return c.toFixed(5);
        })
        .join() +
      "<br>";
  }
  document.getElementById("events").innerHTML = "<div>" + content + "</div>";
  // return false to stop event propagation
  return false;
}
```
