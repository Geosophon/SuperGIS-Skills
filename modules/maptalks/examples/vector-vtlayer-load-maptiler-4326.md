# vector/vtlayer/load-maptiler-4326

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/vtlayer/load-maptiler-4326/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const token = "uKYsZQZpm72WlbSgH9B7";

/**start**/
const map = new maptalks.Map("map", {
  center: [-74.00912099912109, 40.71107610933129],
  zoom: 12,
  spatialReference: "EPSG:4326"
});

const vt = new maptalks.VectorTileLayer("vt", {
  urlTemplate: `https://api.maptiler.com/tiles/v3-4326/{z}/{x}/{y}.pbf?key=${token}`
});

const group = new maptalks.GroupGLLayer("group", [vt]).addTo(map);
/**end**/
```
