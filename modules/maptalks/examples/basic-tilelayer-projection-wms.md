# basic/tilelayer-projection/wms

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/wms/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 6,
  spatialReference: {
    projection: "EPSG:4326",
  },
  baseLayer: new maptalks.WMSTileLayer("wms", {
    tileSystem: [1, -1, -180, 90],
    urlTemplate: "https://ows.terrestris.de/osm/service",
    crs: "EPSG:4326",
    layers: "OSM-WMS",
    styles: "",
    version: "1.3.0",
    format: "image/png",
    transparent: true,
    uppercase: true,
  }),
  attribution: {
    content: "&copy ows.terrestris.de",
  },
});
```
