# draw-freehand

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/draw-freehand.html`

## 页面

```html
---
layout: example.html
title: Freehand Drawing
shortdesc: Example using the ol/interaction/Draw interaction in freehand mode.
docs: >
  This example demonstrates the `ol/interaction/Draw` in freehand mode.  During
  freehand drawing, points are added while dragging.  Set `freehand: true` to
  enable freehand mode.  Note that freehand mode can be conditionally enabled
  by using the `freehandCondition` option.  For example to toggle freehand mode
  with the `Shift` key, use `freehandCondition: shiftKeyOnly`.
tags: "draw, edit, freehand, vector"
---
<div id="map" class="map"></div>
<form>
  <label for="type">Geometry type &nbsp;</label>
  <select id="type">
    <option value="LineString">LineString</option>
    <option value="Polygon">Polygon</option>
    <option value="Circle">Circle</option>
    <option value="None">None</option>
  </select>
  <label for="freehand">Freehand Activated</label>
  <input type="checkbox" id="freehand" checked />
</form>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Draw from '../src/ol/interaction/Draw.js';
import TileLayer from '../src/ol/layer/Tile.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import OSM from '../src/ol/source/OSM.js';
import VectorSource from '../src/ol/source/Vector.js';

const raster = new TileLayer({
  source: new OSM(),
});

const source = new VectorSource({wrapX: false});

const vector = new VectorLayer({
  source: source,
});

const map = new Map({
  layers: [raster, vector],
  target: 'map',
  view: new View({
    center: [-11000000, 4600000],
    zoom: 4,
  }),
});

const typeSelect = document.getElementById('type');

const freehandCheckbox = document.getElementById('freehand');

let draw; // global so we can remove it later
function addInteraction() {
  if (typeSelect.value !== 'None') {
    draw = new Draw({
      source: source,
      type: typeSelect.value,
      freehand: freehandCheckbox.checked,
    });
    map.addInteraction(draw);
  }
}

/**
 * Handle change event.
 */
typeSelect.onchange = function () {
  map.removeInteraction(draw);
  addInteraction();
};

/**
 * Handle change event.
 */
freehandCheckbox.onchange = function () {
  if (draw) {
    draw.setFreehand(freehandCheckbox.checked);
  }
};

addInteraction();
```
