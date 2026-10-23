# basic/tilelayer-projection/arcgis-tile

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/arcgis-tile/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const arcUrl =
  "https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer";

maptalks.SpatialReference.loadArcgis(arcUrl + "?f=pjson", function (err, conf) {
  if (err) {
    throw new Error(err);
  }
  const ref = conf.spatialReference;
  ref.projection = "EPSG:3857";
  ref.fullExtent = null;
  const map = new maptalks.Map("map", {
    center: [121, 0],
    zoom: 1,
    minZoom: 1,
    maxZoom: 16,
    spatialReference: ref,
    baseLayer: new maptalks.TileLayer("base", {
      tileSystem: conf.tileSystem,
      tileSize: conf.tileSize,
      urlTemplate: arcUrl + "/tile/{z}/{y}/{x}",
      attribution:
        '&copy; <a target="_blank" href="' + arcUrl + '"">ArcGIS</a>',
    }),
  });
});
```
