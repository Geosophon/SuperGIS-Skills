# basic/style/text-marker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/style/text-marker/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.49856],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const layer = new maptalks.VectorLayer("vector").addTo(map);

const text = new maptalks.Marker([-0.113049, 51.49856], {
  properties: {
    name: "Hello\nMapTalks",
  },
  symbol: {
    textFaceName: "sans-serif",
    textName: "{name}", // value from name in geometry's properties
    textWeight: "normal", // 'bold', 'bolder'
    textStyle: "normal", // 'italic', 'oblique'
    textSize: 40,
    textFont: null, // same as CanvasRenderingContext2D.font, override textName, textWeight and textStyle
    textFill: "#34495e",
    textOpacity: 1,
    textHaloFill: "#fff",
    textHaloRadius: 5,
    textWrapWidth: null,
    textWrapCharacter: "\n",
    textLineSpacing: 0,

    textDx: 0,
    textDy: 0,

    textHorizontalAlignment: "middle", //left | middle | right | auto
    textVerticalAlignment: "middle", // top | middle | bottom | auto
    textAlign: "center", // left | right | center | auto
  },
}).addTo(layer);
```
