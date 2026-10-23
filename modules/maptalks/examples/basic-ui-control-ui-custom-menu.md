# basic/ui-control/ui-custom-menu

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/ui-custom-menu/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="info"></div>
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

const options = {
  custom: true,
  items:
    '<ul class="custom_menu">' +
    '<li onclick="clickItem(this);">Locate</li>' +
    '<li onclick="clickItem(this);">Mark</li>' +
    '<li onclick="clickItem(this);">Identify</li>' +
    '<li onclick="clickItem(this);">About</li>' +
    "</ul>",
};
map.setMenu(options).openMenu();

map.on("contextmenu", function (e) {
  map.openMenu(e.coordinate);
});

function clickItem(dom) {
  document.getElementById("info").innerHTML = dom.innerText + " clicked";
}
```
