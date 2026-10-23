# basic/tilelayer-projection/tile-opacity

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/tile-opacity/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 11,
  attribution: {
    content: "$(attribution), &copy ESRI",
  },
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate:
      "https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}.jpg",
  }),
});

map.addLayer(
  new maptalks.TileLayer("carto", {
    opacity: 0.6, // TileLayer's opacity, 0-1
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  })
);
```
