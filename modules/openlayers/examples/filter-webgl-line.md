# filter-webgl-line

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/filter-webgl-line.html`

## 页面

```html
---
layout: example.html
title: Applying a filter along lines rendered with WebGL
shortdesc: Example showing how filtering a line using the M parameter is represented with the WebGL renderer
docs: >
  This example showcases how the `['line-metric']` operator can be used to style and partially filter lines which
    contain an M ("measure") parameter in their coordinates. For each trajectory the timestamp is stored in the M
    parameter using an `XYM` layout. This let us show the progression on a specific time for each trajectory on the map.
experimental: true
tags: "draw, vector, webgl, line, line-metric, measure, layout"
---
<div id="map" class="map"></div>
<form>
  Current time shown:<br>
  <input style="width: 50%" type="range" class="uniform" id="time-input" name="maxT" min="1303200000" max="1303240000" value="1303240000">
  <span id="time-value"></span>
</form>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import IGC from '../src/ol/format/IGC.js';
import TileLayer from '../src/ol/layer/Tile.js';
import WebGLVectorLayer from '../src/ol/layer/WebGLVector.js';
import OSM from '../src/ol/source/OSM.js';
import VectorSource from '../src/ol/source/Vector.js';

const igcUrls = [
  'data/igc/Clement-Latour.igc',
  'data/igc/Damien-de-Baenst.igc',
  'data/igc/Sylvain-Dhonneur.igc',
  'data/igc/Tom-Payne.igc',
  'data/igc/Ulrich-Prinz.igc',
];

const source = new VectorSource({
  features: [],
});

const format = new IGC();
for (let i = 0; i < igcUrls.length; ++i) {
  fetch(igcUrls[i])
    .then((resp) => resp.text())
    .then((data) => {
      const features = format.readFeatures(data, {
        featureProjection: 'EPSG:3857',
      });
      source.addFeatures(features);
    });
}

let timestamp = 1303240000;
const vectorLayer = new WebGLVectorLayer({
  source,
  style: [
    {
      style: {
        'stroke-width': 4,
        'stroke-color': [
          'interpolate',
          ['linear'],
          ['line-metric'],
          1303200000,
          'hsl(312,100%,39%)',
          1303240000,
          'hsl(36,100%,45%)',
        ],
      },
      filter: ['<=', ['line-metric'], ['var', 'timestamp']],
    },
  ],
  variables: {
    timestamp,
  },
});

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
    vectorLayer,
  ],
  target: 'map',
  view: new View({
    center: [703365.7089403362, 5714629.865071137],
    zoom: 9,
  }),
});

function showTime() {
  const dateTime = new Date(timestamp * 1000);
  document.getElementById('time-value').textContent = dateTime.toUTCString();
}
document.getElementById('time-input').addEventListener('input', (event) => {
  timestamp = parseFloat(event.target.value);
  vectorLayer.updateStyleVariables({timestamp});
  showTime();
  map.render();
});
showTime();
```
