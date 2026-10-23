# basic/tilelayer-projection/wmts-tile

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/wmts-tile/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const url =
  "https://t0.tianditu.gov.cn/vec_c/wmts?request=GetCapabilities&service=wmts&tk=YOUR_TOKEN";

maptalks.SpatialReference.loadWMTS(url, (err, conf) => {
  if (err) {
    throw new Error(err);
  }
  const params = conf[0];
  params.urlTemplate += "&tk=YOUR_TOKEN";
  let spatialReference = params.spatialReference;
  const tileLayer = new maptalks.TileLayer("tilelayer", params);
  spatialReference = params.spatialReference;

  new maptalks.Map("map", {
    center: [114.3404041441181, 30.548730054693106],
    zoom: 10,
    spatialReference: spatialReference,
    baseLayer: tileLayer,
  });
});
```
