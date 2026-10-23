# webgl-draw-line

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/webgl-draw-line.html`

## 页面

```html
---
layout: example.html
title: Draw lines rendered with WebGL
shortdesc: Example showing how stroke styling options are represented with the WebGL renderer
docs: >
  This example lets you tweak the stroke styling options dynamically to see how they affect line rendering. The line string showing by default can be modified and new ones can be drawn by single-clicking on the map.
experimental: true
tags: "draw, vector, webgl, line, dash"
---
<div id="map" class="map"></div>
<form>
  <div class="form-group">Cap type &nbsp;
    <label class="radio-inline">
      <input type="radio" class="uniform" name="capType" value="butt" checked/> <code>butt</code>&nbsp;
    </label>
    <label class="radio-inline">
      <input type="radio" class="uniform" name="capType" value="round"/> <code>round</code>&nbsp;
    </label>
    <label class="radio-inline">
      <input type="radio" class="uniform" name="capType" value="square"/> <code>square</code>&nbsp;
    </label>
  </div>
  <div class="form-group">Join type &nbsp;
    <label class="radio-inline">
      <input type="radio" class="uniform" name="joinType" value="miter" checked/> <code>miter</code>&nbsp;
    </label>
    <label class="radio-inline">
      <input type="radio" class="uniform" name="joinType" value="round"/> <code>round</code>&nbsp;
    </label>
    <label class="radio-inline">
      <input type="radio" class="uniform" name="joinType" value="bevel"/> <code>bevel</code>&nbsp;
    </label>
  </div>
  <div class="form-group">
    <label>
      Line width (pixels)
      <input type="range" class="uniform" name="width" min="1" max="40" value="8">
    </label>
    <span id="value-width">12</span>
  </div>
  <div class="form-group">
    <label>
      Miter limit (ratio)
      <input type="range" class="uniform" name="miterLimit" min="1" max="20" value="10" step="0.1">
    </label>
    <span id="value-miterLimit">10</span>
  </div>
  <div class="form-group">
    <label>
      Line offset (pixels)
      <input type="range" class="uniform" name="offset" min="-40" max="40" value="0">
    </label>
    <span id="value-offset">0</span>
  </div>
  <div class="form-group">
    <label>
      <input type="checkbox" class="rebuild" id="dashEnable">
      Enable dashes
    </label>
    </div>
  <div class="form-group" style="margin-left: 18px">
    <label>
      Line dash pattern (px)
      <input type="number" class="uniform" name="dashLength1" min="0" max="100" value="25">
      <input type="number" class="uniform" name="dashLength2" min="0" max="100" value="15">
      <input type="number" class="uniform" name="dashLength3" min="0" max="100" value="15">
      <input type="number" class="uniform" name="dashLength4" min="0" max="100" value="15">
    </label>
  </div>
  <div class="form-group" style="margin-left: 18px">
    <label>
      Line dash offset (pixels)
      <input type="range" class="uniform" name="dashOffset" min="-200" max="200" value="0">
    </label>
    <span id="value-dashOffset">0</span>
  </div>
  <div class="form-group">
    <label>
      <input type="checkbox" class="rebuild" id="patternEnable">
      Enable image pattern
    </label>
  </div>
  <div class="form-group" style="margin-left: 18px">
    <label>
      Pattern spacing (pixels)
      <input type="range" class="uniform" name="patternSpacing" min="0" max="64" value="0">
    </label>
    <span id="value-patternSpacing">0</span>
  </div>
  <div class="form-group" style="margin-left: 18px">
    <label>
      Pattern start offset (pixels)
      <input type="range" class="uniform" name="patternOffset" min="0" max="64" value="0">
    </label>
    <span id="value-patternOffset">0</span>
  </div>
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
import WebGLVectorLayer from '../src/ol/layer/WebGLVector.js';
import {fromLonLat} from '../src/ol/proj.js';
import OSM from '../src/ol/source/OSM.js';
import VectorSource from '../src/ol/source/Vector.js';

/** @type {import('../src/ol/style/flat.js').StyleVariables} */
const styleVariables = {
  width: 12,
  offset: 0,
  capType: 'butt',
  joinType: 'miter',
  miterLimit: 10, // ratio
  dashLength1: 25,
  dashLength2: 15,
  dashLength3: 15,
  dashLength4: 15,
  dashOffset: 0,
  patternSpacing: 0,
  patternOffset: 0,
};

const source = new VectorSource({
  url: 'data/geojson/switzerland.geojson',
  format: new GeoJSON(),
});

/**
 * @param {boolean} dash Include line dash
 * @param {boolean} pattern Include image pattern
 * @return {import('../src/ol/style/flat.js').FlatStyle} Generated style
 */
const getStyle = (dash, pattern) => {
  let newStyle = {
    'stroke-width': ['var', 'width'],
    'stroke-color': 'rgba(24,86,34,0.7)',
    'stroke-offset': ['var', 'offset'],
    'stroke-miter-limit': ['var', 'miterLimit'],
    'stroke-line-cap': ['var', 'capType'],
    'stroke-line-join': ['var', 'joinType'],
  };
  if (dash) {
    newStyle = {
      ...newStyle,
      'stroke-line-dash': [
        ['var', 'dashLength1'],
        ['var', 'dashLength2'],
        ['var', 'dashLength3'],
        ['var', 'dashLength4'],
      ],
      'stroke-line-dash-offset': ['var', 'dashOffset'],
    };
  }
  if (pattern) {
    delete newStyle['stroke-color'];
    newStyle = {
      ...newStyle,
      'stroke-pattern-src': 'data/dot.svg',
      'stroke-pattern-spacing': ['var', 'patternSpacing'],
      'stroke-pattern-start-offset': ['var', 'patternOffset'],
    };
  }
  return newStyle;
};

/** @type {import('../src/ol/style/flat.js').FlatStyle} */
let style = getStyle(false, false);

let vector = new WebGLVectorLayer({
  source,
  style,
  variables: {...styleVariables},
});

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
    vector,
  ],
  target: 'map',
  view: new View({
    center: fromLonLat([8.43, 46.82]),
    zoom: 7,
  }),
});

const rebuildStyle = () => {
  const dash = document.getElementById('dashEnable').checked;
  const pattern = document.getElementById('patternEnable').checked;
  style = getStyle(dash, pattern);
  map.removeLayer(vector);
  vector = new WebGLVectorLayer({
    source,
    style,
    variables: {...styleVariables},
  });
  map.addLayer(vector);
};

const modify = new Modify({source: source});
map.addInteraction(modify);

let draw, snap; // global so we can remove them later

function addInteractions() {
  draw = new Draw({
    source: source,
    type: 'LineString',
  });
  map.addInteraction(draw);
  snap = new Snap({source: source});
  map.addInteraction(snap);
}

addInteractions();

const inputListener = (event) => {
  const variableName = event.target.name;
  if (event.target.type === 'radio') {
    styleVariables[variableName] = event.target.value;
  } else {
    styleVariables[variableName] = parseFloat(event.target.value);
  }
  vector.updateStyleVariables(styleVariables);
  const valueSpan = document.getElementById(`value-${variableName}`);
  if (valueSpan) {
    valueSpan.textContent = String(styleVariables[variableName]);
  }
  map.render();
};
document
  .querySelectorAll('input.uniform')
  .forEach((input) => input.addEventListener('input', inputListener));
document
  .querySelectorAll('input.rebuild')
  .forEach((input) => input.addEventListener('input', rebuildStyle));
```
