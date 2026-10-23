# basic/interaction/edit-label

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/edit-label/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:startEdit();">Start edit</a
  ><a href="javascript:endEdit();">End edit</a>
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

const layer = new maptalks.VectorLayer("v").addTo(map);

const label = new maptalks.Label("label with box", [-0.117, 51.496], {
  textSymbol: {
    textFaceName: "sans-serif",
    textFill: "#fff",
    textSize: 18,
  },
  boxStyle: {
    padding: [12, 8],
    symbol: {
      markerType: "square",
      markerFillOpacity: 0.9,
      markerLineColor: "#34495e",
      markerFill: "#34495e",
      markerLineWidth: 1,
    },
  },
}).addTo(layer);

startEdit();

function startEdit() {
  label.startEditText();
}

function endEdit() {
  label.endEditText();
}
```
