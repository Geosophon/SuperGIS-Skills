# basic/ui-control/ui-custom-infownd

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/ui-custom-infownd/index.html`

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

const coordinate = map.getCenter().toFixed(3);

const options = {
  // 'autoOpenOn' : 'click',  //set to null if not to open window when clicking on map
  single: false,
  width: 183,
  height: 105,
  custom: true,
  dx: -3,
  dy: -12,
  content:
    '<div class="content">' +
    '<div class="pop_title">Custom InfoWindow</div>' +
    '<div class="pop_time">' +
    new Date().toLocaleTimeString() +
    "</div><br>" +
    '<div class="pop_dept">' +
    coordinate.x +
    "</div>" +
    '<div class="pop_dept">' +
    coordinate.y +
    "</div>" +
    '<div class="arrow"></div>' +
    "</div>",
};
const infoWindow = new maptalks.ui.InfoWindow(options);
infoWindow.addTo(map).show(coordinate);
```
