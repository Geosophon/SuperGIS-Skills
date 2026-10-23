# basic/geometry/flash-geometry

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/geometry/flash-geometry/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane"><a href="javascript:flash();">Flash</a></div>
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

const marker = new maptalks.Marker(map.getCenter(), {
  symbol: {
    textFaceName: "sans-serif",
    textName: "FLASH\nME",
    textFill: "#34495e",
    textSize: 40,
    textHaloColor: "white",
    textHaloRadius: 8,
  },
});

new maptalks.VectorLayer("vector", marker).addTo(map);

function flash() {
  marker.flash(
    200, // flash interval in ms
    5, // count
    function () {
      // callback when flash end
      alert("flash ended");
    }
  );
}
```
