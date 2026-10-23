# basic/style/line-pattern-animation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/line-pattern-animation/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 12,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

const line = new maptalks.LineString(
  [map.getCenter().sub(0.1, 0), map.getCenter().add(0.1, 0)],
  {
    symbol: {
      linePatternFile: "{res}/patterns/pattern.png",
      linePatternDx: 0,
      lineWidth: 10,
    },
  }
).addTo(layer);

line.animate(
  {
    symbol: {
      // 20 is the width of pattern.png to ensure seamless animation
      linePatternDx: 20,
    },
  },
  {
    repeat: true,
  }
);
```
