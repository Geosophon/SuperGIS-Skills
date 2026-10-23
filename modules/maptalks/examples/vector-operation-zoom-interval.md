# vector/operation/zoom-interval

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/operation/zoom-interval/index.html`

## 页面

```html
<script type="text/javascript" src="/lib/mt.gui.min.js"></script>

<div id="map" class="container"></div>
```

## 脚本

```js
/**start**/
const map = new maptalks.Map("map", {
  center: [-0.113049, 51.498568],
  zoom: 16,
  zoomControl: true
});

const vtLayer = new maptalks.VectorTileLayer("vt", {
  urlTemplate: "http://tile.maptalks.com/test/planet-single/{z}/{x}/{y}.mvt",
  style: "{res}/styles/maptalks-common/style.json",
  minZoom: 14,
  maxZoom: 18
});

const groupLayer = new maptalks.GroupGLLayer("group", [vtLayer]).addTo(map);

function setMinZoom(value) {
  vtLayer.config({
    minZoom: value
  });
  vtLayer.getRenderer().setToRedraw();
}

function setMaxZoom(value) {
  vtLayer.config({
    maxZoom: value
  });
  vtLayer.getRenderer().setToRedraw();
}
/**end**/

const gui = new mt.GUI();

gui
  .add({
    type: "slider",
    label: "最小级别",
    value: 14,
    min: 0,
    max: 20,
    step: 1
  })
  .onChange((value) => {
    setMinZoom(value);
  });

gui
  .add({
    type: "slider",
    label: "最大级别",
    value: 18,
    min: 0,
    max: 20,
    step: 1
  })
  .onChange((value) => {
    setMaxZoom(value);
  });
```
