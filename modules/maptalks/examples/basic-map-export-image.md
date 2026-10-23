# basic/map/export-image

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/basic/map/export-image/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane"><a href="javascript:save();">Export image</a></div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    // crossOrigin : 'anonymous', // required if renderer is canvas
    // renderer : 'canvas',
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

new maptalks.VectorLayer("v", new maptalks.Marker(map.getCenter())).addTo(map);

// Export map to an image
// External image(tiles, marker images) hosts need to support CORS
function save() {
  const data = map.toDataURL({
    mimeType: "image/jpeg", // or 'image/png'
    save: true, // to pop a save dialog
    fileName: "map", // file name
  });
}
```
