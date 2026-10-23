# basic/animation/custom-anim

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/animation/custom-anim/index.html`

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
const marker = new maptalks.Marker([-0.113049, 51.498568], {
  symbol: {
    markerType: "ellipse",
    markerWidth: 50,
    markerHeight: 50,
    markerFill: "rgb(216,115,149)",
    markerFillOpacity: 0.8,
    markerLineColor: "#fff",
    markerLineWidth: 3,
  },
}).addTo(layer);

const targetStyles = {
  symbol: {
    markerWidth: 200,
    markerHeight: 200,
  },
};

// animate by maptalks.animation.Animation
const player = maptalks.animation.Animation.animate(
  targetStyles,
  {
    duration: 1000,
    easing: "out",
  },
  // callback of each frame
  function step(frame) {
    if (frame.state.playState === "running") {
      marker.updateSymbol(frame.styles.symbol);
    }
  }
);

setTimeout(function () {
  player.play();
}, 600);
```
