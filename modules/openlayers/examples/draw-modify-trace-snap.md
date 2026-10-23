# draw-modify-trace-snap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/draw-modify-trace-snap.html`

## 页面

```html
---
layout: example.html
title: Draw, modify, trace and snap
shortdesc: Using the draw, modify, and snap interactions to edit existing geometries with tracing enabled.
docs: >
  The Draw and Modify interactions have a <code>trace</code> option to enable tracing
  around existing features.  This example uses the <code>traceSource</code> option
  to trace features from one source and add them to another source.  When drawing, the first click
  on an edge of the target feature will start tracing. The second click on the edge
  will stop tracing.  When modifying, dragging a vertex onto an edge of the target feature will activate
  tracing for the next drag. Now when an adjacent vertex is dragged onto the edge, the segment between the two vertices
  will be traced along the target feature. If a different vertex is dragged, no tracing will occur.
tags: "draw, modify, trace, vector, snap, topology"
---
<div id="map" class="map"></div>
<form>
  <label for="type">Draw geometry mode &nbsp;</label>
  <select id="type">
    <option value="Polygon">Polygon</option>
    <option value="LineString">LineString</option>
    <option value="None">Modify only</option>
  </select>
</form>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import GeoJSON from '../src/ol/format/GeoJSON.js';
import Draw from '../src/ol/interaction/Draw.js';
import Modify from '../src/ol/interaction/Modify.js';
import Snap from '../src/ol/interaction/Snap.js';
import TileLayer from '../src/ol/layer/Tile.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import ImageTile from '../src/ol/source/ImageTile.js';
import VectorSource from '../src/ol/source/Vector.js';

const raster = new TileLayer({
  source: new ImageTile({
    url: 'https://api.maptiler.com/maps/satellite/{z}/{x}/{y}.jpg?key=YOUR_TOKEN',
    maxZoom: 20,
  }),
});

// features in this layer will be snapped to
const baseVector = new VectorLayer({
  source: new VectorSource({
    format: new GeoJSON(),
    url: 'data/geojson/fire.json',
  }),
  style: {
    'fill-color': 'rgba(255, 0, 0, 0.3)',
    'stroke-color': 'rgba(255, 0, 0, 0.9)',
    'stroke-width': 0.5,
  },
});

// this is where the drawn features go
const drawVector = new VectorLayer({
  source: new VectorSource(),
  style: {
    'stroke-color': 'rgba(100, 255, 0, 1)',
    'stroke-width': 2,
    'fill-color': 'rgba(100, 255, 0, 0.3)',
  },
});

const map = new Map({
  layers: [raster, baseVector, drawVector],
  target: 'map',
  view: new View({
    center: [-13378949, 5943751],
    zoom: 11,
    maxZoom: 23,
  }),
});

let drawInteraction;

const snapInteraction = new Snap({
  source: baseVector.getSource(),
});

const modifyInteraction = new Modify({
  source: drawVector.getSource(),
  trace: true,
  traceSource: baseVector.getSource(),
});

const typeSelect = document.getElementById('type');

function addInteraction() {
  const value = typeSelect.value;
  map.addInteraction(modifyInteraction);
  if (value !== 'None') {
    drawInteraction = new Draw({
      type: value,
      source: drawVector.getSource(),
      trace: true,
      traceSource: baseVector.getSource(),
      style: {
        'stroke-color': 'rgba(255, 255, 100, 0.5)',
        'stroke-width': 1.5,
        'fill-color': 'rgba(255, 255, 100, 0.25)',
        'circle-radius': 6,
        'circle-fill-color': 'rgba(255, 255, 100, 0.5)',
      },
    });
    drawInteraction.once('drawend', () => {
      typeSelect.value = 'None';
      setTimeout(changeDrawMode, 0);
    });
    map.addInteraction(drawInteraction);
  }
  map.addInteraction(snapInteraction);
}

function changeDrawMode() {
  if (drawInteraction) {
    map.removeInteraction(drawInteraction);
    drawInteraction = null;
  }
  map.removeInteraction(modifyInteraction);
  map.removeInteraction(snapInteraction);
  addInteraction();
}
typeSelect.onchange = changeDrawMode;
addInteraction();
```
