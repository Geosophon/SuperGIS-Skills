# basic/animation/line-animateshow

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/animation/line-animateshow/index.html`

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

const line = new maptalks.LineString(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
    [-0.107049, 51.491568],
  ],
  {
    visible: false,
    arrowStyle: "classic",
    arrowPlacement: "vertex-last",
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 6,
    },
  }
);

new maptalks.VectorLayer("vector", line).addTo(map);

replay();

function replay() {
  line.hide();
  // line's animateShow
  line.animateShow(
    {
      duration: 1500,
      easing: "out",
    },
    function (frame) {
      if (frame.state.playState === "finished") {
        console.info("finished");
      }
    }
  );
}
```
