# vector/operation/layer-json

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/operation/layer-json/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div id="info"></div>
```

## 脚本

```js
/**start**/
const map = new maptalks.Map("map", {
  center: [10.03808, 51.199505],
  zoom: 14
});

const vtLayer = new maptalks.VectorTileLayer("vt", {
  urlTemplate: "http://tile.maptalks.com/test/planet-single/{z}/{x}/{y}.mvt",
  style: "{res}/styles/maptalks-common/style.json"
});

const groupLayer = new maptalks.GroupGLLayer("group", [vtLayer]).addTo(map);

document.getElementById("info").innerHTML = JSON.stringify(vtLayer.toJSON());
/**end**/
```
