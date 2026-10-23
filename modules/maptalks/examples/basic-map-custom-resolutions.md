# basic/map/custom-resolutions

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/custom-resolutions/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const MAX_ZOOM = 28;
const spatialReference = {
  projection: "EPSG:3857",
  resolutions: (function () {
    const resolutions = [];
    const d = 2 * 6378137 * Math.PI;
    for (let i = 0; i < MAX_ZOOM; i++) {
      resolutions[i] = d / (256 * Math.pow(2, i));
    }
    return resolutions;
  })(),
  fullExtent: {
    top: 6378137 * Math.PI,
    left: -6378137 * Math.PI,
    bottom: -6378137 * Math.PI,
    right: 6378137 * Math.PI,
  },
};

const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  spatialReference: spatialReference,
  baseLayer: new maptalks.TileLayer("base", {
    maxAvailableZoom: 20,
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
  layers: [new maptalks.VectorLayer("v")],
});
```
