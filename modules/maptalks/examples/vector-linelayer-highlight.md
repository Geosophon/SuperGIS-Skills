# vector/linelayer/highlight

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/linelayer/highlight/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:hightlight();">Highlight all</a>
  <a href="javascript:cancelHightlight();">Cancel highlight</a>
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

const lineLayer = new maptalks.LineStringLayer("linelayer");
const lines = [];
for (let i = 0; i < 3; i++) {
  const line = new maptalks.LineString(
    [
      [-0.123049 + 0.02 * i, 51.500568],
      [-0.136049 + 0.02 * i, 51.500568],
    ],
    {
      symbol: {
        lineColor: "#1bbc9b",
        lineWidth: 3,
      },
    }
  ).addTo(lineLayer);
  line
    .on("mouseenter", function (e) {
      e.target.updateSymbol({
        lineColor: "#f00",
        lineWidth: 5,
      });
    })
    .on("mouseout", function (e) {
      e.target.updateSymbol({
        lineColor: "#1bbc9b",
        lineWidth: 3,
      });
    });
  lines.push(line);
}

function hightlight() {
  lines.forEach(function (line) {
    line.updateSymbol({
      lineColor: "#f00",
      lineWidth: 5,
    });
  });
}

function cancelHightlight() {
  lines.forEach(function (line) {
    line.updateSymbol({
      lineColor: "#1bbc9b",
      lineWidth: 3,
    });
  });
}
const groupLayer = new maptalks.GroupGLLayer("group", [lineLayer]).addTo(map);
```
