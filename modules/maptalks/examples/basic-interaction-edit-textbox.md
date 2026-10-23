# basic/interaction/edit-textbox

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/interaction/edit-textbox/index.html`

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

const textbox = new maptalks.TextBox(
  "This is a textbox, with very long content", // content
  [-0.113049, 51.498568], // coordinate
  200, // width
  90, // height
  {
    draggable: true,
    textStyle: {
      wrap: true, // auto wrap text
      padding: [12, 8], // padding of textbox
      verticalAlignment: "top",
      horizontalAlignment: "right",
      symbol: {
        textFaceName: "monospace",
        textFill: "#34495e",
        textHaloFill: "#fff",
        textHaloRadius: 4,
        textSize: 18,
        textWeight: "bold",
      },
    },
    boxSymbol: {
      // box's symbol
      markerType: "square",
      markerFill: "rgb(135,196,240)",
      markerFillOpacity: 0.9,
      markerLineColor: "#34495e",
      markerLineWidth: 1,
    },
  }
);

new maptalks.VectorLayer("vector", textbox).addTo(map);

startEdit();

function startEdit() {
  textbox.startEdit();
}

function endEdit() {
  textbox.endEdit();
}
```
