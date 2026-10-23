# vector/pointlayer/get-by-id

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maptalks-examples/public/codes/vector/pointlayer/get-by-id/index.html`

## 页面

```html
<div id="map" class="container"></div>
<div class="pane">
  <a href="javascript:get100();">Get Id of 100</a
  ><a href="javascript:get200();">Get Id of 200</a>
</div>
```

## 脚本

```js
const map = new maptalks.Map("map", {
  center: [121.4954, 31.2385],
  zoom: 14,
  baseLayer: new maptalks.TileLayer("base", {
    urlTemplate: "{urlTemplate}",
    subdomains: ["a", "b", "c", "d"],
    attribution: "{attribution}",
  }),
});

const pointLayer = new maptalks.PointLayer("point");

const marker1 = new maptalks.Marker([121.475542, 31.233812], {
  id: 100,
  symbol: {
    markerFill: "#747474",
    markerFillOpacity: 0.5,
    markerType: "ellipse",
    markerWidth: 200,
    markerHeight: 200,
    textFaceName: "sans-serif",
    textName: "100",
    textFill: "#22be9e",
    textHorizontalAlignment: "right",
    textSize: 40,
    textDx: 40,
    textDy: -90,
  },
});

const marker2 = new maptalks.Marker([121.495542, 31.233812], {
  id: 200,
  symbol: {
    markerFill: "#747474",
    markerFillOpacity: 0.5,
    markerType: "ellipse",
    markerWidth: 200,
    markerHeight: 200,
    textFaceName: "sans-serif",
    textName: "200",
    textFill: "#22be9e",
    textHorizontalAlignment: "right",
    textSize: 40,
    textDx: 40,
    textDy: -90,
  },
});

const marker3 = new maptalks.Marker([121.515542, 31.233812], {
  id: 300,
  symbol: {
    markerFill: "#747474",
    markerFillOpacity: 0.5,
    markerType: "ellipse",
    markerWidth: 200,
    markerHeight: 200,
    textFaceName: "sans-serif",
    textName: "300",
    textFill: "#22be9e",
    textHorizontalAlignment: "right",
    textSize: 40,
    textDx: 40,
    textDy: -90,
  },
});

pointLayer.addGeometry([marker1, marker2, marker3]);

const groupLayer = new maptalks.GroupGLLayer("group", [pointLayer]);
groupLayer.addTo(map);

function get100() {
  const marker = pointLayer.getGeometryById(100);
  marker.updateSymbol({
    markerFill: "#f00",
  });
}

function get200() {
  const marker = pointLayer.getGeometryById(200);
  marker.updateSymbol({
    markerFill: "#f00",
  });
}
```
