# basic/tilelayer-projection/max-zoom

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/tilelayer-projection/max-zoom/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const center = [105.08052356963802, 36.04231948670001];

// set maxNativeZoom to 24
const MAX_ZOOM = 25;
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
};

const map = new maptalks.Map("map", {
  center: center,
  spatialReference,
  zoom: 4,
  baseLayer: new maptalks.TileLayer("base", {
    maxAvailableZoom: 22,
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});
```
