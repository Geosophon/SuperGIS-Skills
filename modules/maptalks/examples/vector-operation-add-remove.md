# vector/operation/add-remove

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/operation/add-remove/index.html`

## 页面

```html
<script type="text/javascript" src="/lib/mt.gui.min.js"></script>

<div id="map" class="container"></div>
```

## 脚本

```js
/**start**/
const map = new maptalks.Map("map", {
  center: [-74.01, 40.71],
  zoom: 16
});

const vtLayer = new maptalks.VectorTileLayer("vt", {
  urlTemplate: "http://tile.maptalks.com/test/planet-single/{z}/{x}/{y}.mvt",
  style: "{res}/styles/maptalks-common/style.json"
});

const groupLayer = new maptalks.GroupGLLayer("group", [vtLayer]).addTo(map);

function add() {
  if (groupLayer.getLayers().length === 0) {
    groupLayer.addLayer(vtLayer);
  }
}

function remove() {
  groupLayer.removeLayer(vtLayer);
}
/**end**/

const gui = new mt.GUI();

gui
  .add({
    type: "button",
    text: "添加图层"
  })
  .onClick(() => {
    add();
  });

gui
  .add({
    type: "button",
    text: "移除图层"
  })
  .onClick(() => {
    remove();
  });
```
