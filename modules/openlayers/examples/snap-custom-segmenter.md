# snap-custom-segmenter

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/snap-custom-segmenter.html`

## 页面

```html
---
layout: example.html
title: Snap Interaction with Custom Segmenter
shortdesc: Example of using the snap interaction with a custom LineString segmenter.
docs: >
  The Snap interaction can be configured with a custom segmenter for each geometry type.
  In this example, a custom LineString segmenter adds snapping to the midpoint of each segment.
tags: "draw, modify, vector, snap, midpoint"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Draw from '../src/ol/interaction/Draw.js';
import Modify from '../src/ol/interaction/Modify.js';
import Snap from '../src/ol/interaction/Snap.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import VectorSource from '../src/ol/source/Vector.js';

const vector = new VectorLayer({
  background: '#333',
  source: new VectorSource(),
  style: {
    'stroke-color': '#ffcc33',
  },
});

const map = new Map({
  layers: [vector],
  target: 'map',
  view: new View({
    center: [-11000000, 4600000],
    zoom: 4,
  }),
});

const modify = new Modify({
  source: vector.getSource(),
});
map.addInteraction(modify);

const draw = new Draw({
  source: vector.getSource(),
  type: 'LineString',
});
map.addInteraction(draw);

const snap = new Snap({
  source: vector.getSource(),
  segmenters: {
    LineString: (geometry) => {
      const segments = [];
      geometry.forEachSegment((c1, c2) => {
        segments.push([c1, c2], [[(c1[0] + c2[0]) / 2, (c1[1] + c2[1]) / 2]]);
      });
      return segments;
    },
  },
});
map.addInteraction(snap);
```
