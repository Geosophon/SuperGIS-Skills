# vector/linelayer/bind-event

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/linelayer/bind-event/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="info"></div>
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
const line = new maptalks.LineString(
  [
    [-0.131049, 51.498568],
    [-0.107049, 51.498568],
  ],
  {
    symbol: {
      lineColor: "#1bbc9b",
      lineWidth: 6,
    },
  }
).addTo(lineLayer);

line.on("click", () => {
  document.getElementById("info").innerHTML = "响应鼠标点击事件";
});

const groupLayer = new maptalks.GroupGLLayer("group", [lineLayer]).addTo(map);
```
