# vector/vtlayer/load-mapbox

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/vtlayer/load-mapbox/index.html`

## 页面

```html
<div id="map" class="container"></div>
```

## 脚本

```js
const token =
  "YOUR_TOKEN";

/**start**/
const map = new maptalks.Map("map", {
  center: [-74.00912099912109, 40.71107610933129],
  zoom: 16
});

const vt = new maptalks.VectorTileLayer("vt", {
  urlTemplate: `https://api.mapbox.com/v4/mapbox.mapbox-streets-v8/{z}/{x}/{y}.vector.pbf?access_token=${token}`,
  style: "{res}/styles/mapbox-light/style.json"
});

const group = new maptalks.GroupGLLayer("group", [vt]).addTo(map);
/**end**/
```
