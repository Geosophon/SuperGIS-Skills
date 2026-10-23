# basic/ui-control/ui-geo-menu

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/ui-control/ui-geo-menu/index.html`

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
const geometry = new maptalks.Marker([-0.113049, 51.49856]).addTo(layer);
const options = {
  items: [
    {
      item: "item1",
      click: function () {
        alert("Click item1");
      },
    },
    "-",
    {
      item: "item2",
      click: function () {
        alert("Click item2");
      },
    },
  ],
};
geometry.setMenu(options).openMenu();
```
