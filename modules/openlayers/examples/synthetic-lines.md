# synthetic-lines

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/synthetic-lines.html`

## 页面

```html
---
layout: example.html
title: Synthetic Lines
shortdesc: Synthetic lines example.
docs: >

tags: "vector"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Feature from '../src/ol/Feature.js';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import LineString from '../src/ol/geom/LineString.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import VectorSource from '../src/ol/source/Vector.js';
import Stroke from '../src/ol/style/Stroke.js';
import Style from '../src/ol/style/Style.js';

const count = 10000;
const features = new Array(count);

let startPoint = [0, 0];
let endPoint;

let delta, deltaX, deltaY;
let signX = 1;
let signY = -1;

// Create a square spiral.
let i;
for (i = 0; i < count; ++i) {
  delta = (i + 1) * 2500;
  if (i % 2 === 0) {
    signY *= -1;
  } else {
    signX *= -1;
  }
  deltaX = delta * signX;
  deltaY = delta * signY;
  endPoint = [startPoint[0] + deltaX, startPoint[1] + deltaY];
  features[i] = new Feature({
    'geometry': new LineString([startPoint, endPoint]),
  });
  startPoint = endPoint;
}

const vector = new VectorLayer({
  source: new VectorSource({
    features: features,
    wrapX: false,
  }),
  style: new Style({
    stroke: new Stroke({
      color: '#666666',
      width: 1,
    }),
  }),
});

const view = new View({
  center: [0, 0],
  zoom: 0,
});

const map = new Map({
  layers: [vector],
  target: 'map',
  view: view,
});
```
