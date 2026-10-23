# basic/ui-control/control-panel

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/control-panel/index.html`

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

const textPanel = new maptalks.control.Panel({
  position: "top-right",
  draggable: true,
  custom: false,
  content: "A draggable text panel.",
  closeButton: true,
});
map.addControl(textPanel);

const customPanel = new maptalks.control.Panel({
  position: "bottom-right",
  draggable: true,
  custom: true,
  content:
    '<div class="content">' +
    "A custom panel.<br>" +
    '<input type="text" height=10 value="a text input"/><br>' +
    '<br><a href="javascript:;" onclick="hide()">close</a>' +
    "</div>",
});
map.addControl(customPanel);

function hide() {
  customPanel.hide();
}
```
