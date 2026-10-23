# basic/ui-control/control-show-hide

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/control-show-hide/index.html`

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

const zoomControl = new maptalks.control.Zoom({
  position: "top-left",
  slider: true,
  zoomLevel: true,
}).addTo(map);

function hide() {
  zoomControl.hide();
}

function show() {
  if (zoomControl.getMap()) {
    zoomControl.show();
  } else {
    map.addControl(zoomControl);
  }
}

function remove() {
  zoomControl.remove();
}

const toolbar = new maptalks.control.Toolbar({
  position: "top-right",
  items: [
    {
      item: "Show",
      click: show,
    },
    {
      item: "Hide",
      click: hide,
    },
    {
      item: "Remove",
      click: remove,
    },
  ],
}).addTo(map);
```
