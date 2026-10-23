# basic/tilelayer-projection/different-projection

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/different-projection/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
// load 3857 tiles in a map with 4326 projection
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 9,
  minZoom: 4,
  maxZoom: 18,
  spatialReference: {
    projection: "EPSG:4326",
  },
  baseLayer: new maptalks.TileLayer("base", {
    spatialReference: {
      projection: "EPSG:3857",
      // other properties necessary for spatial reference
    },
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});
```
