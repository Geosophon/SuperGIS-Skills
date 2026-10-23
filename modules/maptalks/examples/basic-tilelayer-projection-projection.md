# basic/tilelayer-projection/projection

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/projection/index.html`

## 页面

```html
<div class="title left">EPSG:3857</div>
<div class="title right">baidu</div>
<div id="map-3857" class="left"></div>
<div id="map-bd09" class="right"></div>
<div class="title left">EPSG:4326</div>
<div class="title right">identity</div>
<div id="map-4326" class="left"></div>
<div id="map-identity" class="right"></div>
```

## 脚本

```js
const center = [105.08052356963802, 36.04231948670001];

const map3857 = new maptalks.Map("map-3857", {
  center: center,
  zoom: 4,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const mapBD = new maptalks.Map("map-bd09", {
  center: center,
  zoom: 4,
  minZoom: 1,
  maxZoom: 19,
  spatialReference: {
    projection: "baidu",
  },
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate:
      "http://online{s}.map.bdimg.com/tile/?qt=tile&x={x}&y={y}&z={z}&styles=pl",
    subdomains: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
    attribution:
      '&copy; <a target="_blank" href="http://map.baidu.com">Baidu</a>',
  }),
});

const map4326 = new maptalks.Map("map-4326", {
  center: center,
  zoom: 4,
  minZoom: 1,
  maxZoom: 18,
  spatialReference: {
    projection: "EPSG:4326",
  },
  baseLayer: new maptalks.TileLayer("base", {
    tileSystem: [1, -1, -180, 90],
    crossOrigin: "Anonymous",
    urlTemplate:
      "http://t{s}.tianditu.com/DataServer?T=vec_c&x={x}&y={y}&l={z}",
    subdomains: ["1", "2", "3", "4", "5"],
    attribution:
      '&copy; <a target="_blank" href="http://www.tianditu.cn">Tianditu</a>',
  }),
  layers: [
    new maptalks.TileLayer("road", {
      crossOrigin: "Anonymous",
      urlTemplate:
        "http://t{s}.tianditu.com/DataServer?T=cva_c&x={x}&y={y}&l={z}",
      subdomains: ["1", "2", "3", "4", "5"],
      opacity: 1,
    }),
  ],
});
```
