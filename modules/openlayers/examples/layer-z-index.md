# layer-z-index

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/layer-z-index.html`

## 页面

```html
---
layout: example.html
title: Layer Z-Index
shortdesc: Example of ordering layers using Z-index.
docs: >
  There are are two managed layers (square and triangle) and one unmanaged layer (star).</br>
  The Z-index determines the rendering order; with {square: 1, triangle: 0, star: unmanaged} indices, the rendering order is triangle, square and star on top.

tags: "layer, ordering, z-index"
---
<div id="map" class="map"></div>
<div>
  <label for="idx1">
    <input type="number" id="idx1"></input>
    Square layer Z-index
  </label></br>

  <label for="idx2">
    <input type="number" id="idx2"></input>
    Triangle layer Z-index
  </label>
</div>
```

## 脚本

```js
import Feature from '../src/ol/Feature.js';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Point from '../src/ol/geom/Point.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import VectorSource from '../src/ol/source/Vector.js';

const styles = {
  square: {
    'shape-points': 4,
    'shape-radius': 80,
    'shape-angle': Math.PI / 4,
    'shape-stroke-color': 'black',
    'shape-stroke-width': 1,
    'shape-fill-color': 'blue',
  },
  triangle: {
    'shape-points': 3,
    'shape-radius': 80,
    'shape-rotation': Math.PI / 4,
    'shape-stroke-color': 'black',
    'shape-stroke-width': 1,
    'shape-fill-color': 'red',
  },
  star: {
    'shape-points': 5,
    'shape-radius': 80,
    'shape-radius2': 40,
    'shape-rotation': Math.PI / 4,
    'shape-stroke-color': 'black',
    'shape-stroke-width': 1,
    'shape-fill-color': 'green',
  },
};

function createLayer(coordinates, style, zIndex) {
  const feature = new Feature(new Point(coordinates));

  const source = new VectorSource({
    features: [feature],
  });

  const vectorLayer = new VectorLayer({
    source: source,
    style,
  });
  vectorLayer.setZIndex(zIndex);

  return vectorLayer;
}

const layer0 = createLayer([40, 40], styles.star);
const layer1 = createLayer([0, 0], styles.square, 1);
const layer2 = createLayer([0, 40], styles.triangle, 0);

const layers = [];
layers.push(layer1);
layers.push(layer2);

const map = new Map({
  layers: layers,
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 18,
  }),
});

layer0.setMap(map);

function bindInputs(id, layer) {
  const idxInput = document.getElementById('idx' + id);
  idxInput.onchange = function () {
    layer.setZIndex(parseInt(this.value, 10) || 0);
  };
  idxInput.value = String(layer.getZIndex());
}
bindInputs(1, layer1);
bindInputs(2, layer2);
```
