# basic/tilelayer-projection/grouptilelayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/grouptilelayer/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 6,
  pitch: 40,
  attribution: {
    content: " &copy; carto",
  },
  // add 2 TileLayers with a GroupTileLayer
  baseLayer: new maptalks.GroupTileLayer("base", [
    new maptalks.TileLayer("tile2", {
      urlTemplate:
        "https://{s}.basemaps.cartocdn.com/light_nolabels/{z}/{x}/{y}.png",
      subdomains: ["a", "b", "c", "d"],
    }),

    new maptalks.TileLayer("boudaries", {
      urlTemplate:
        "https://{s}.basemaps.cartocdn.com/dark_only_labels/{z}/{x}/{y}.png",
      subdomains: ["a", "b", "c", "d"],
    }),
  ]),
});
```
