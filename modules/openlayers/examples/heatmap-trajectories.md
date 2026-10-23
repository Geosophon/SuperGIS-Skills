# heatmap-trajectories

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/heatmap-trajectories.html`

## 页面

```html
---
layout: example.html
title: Trajectories Heatmap
shortdesc: Demonstrates the use of a heatmap layer with linear geometries.
docs: >
  This example shows linear geometries rendered using a <code>ol/layer/Heatmap</code> layer.<br>
  Data is AIS maritime traffic around Gothenburg transformed into GeoJSON, taken from <a href="https://movingpandas.github.io/movingpandas-website/2-analysis-examples/ship-data.html">this example</a>.
tags: "heatmap, geojson, vector, trajectory, webgl"
---
<div id="map" class="map"></div>
<form>
  <label for="radius">radius size</label>
  <input id="radius" type="range" min="1" max="50" step="1" value="5"/>
  <label for="blur">blur size</label>
  <input id="blur" type="range" min="1" max="50" step="1" value="15"/>
  <label for="shiptype-filter">Filter by type of ship:</label>
  <select id="shiptype-filter">
      <option>All</option>
      <option>Passenger</option>
      <option>HSC</option>
      <option>Tanker</option>
      <option>Cargo</option>
      <option>Sailing</option>
      <option>Other</option>
      <option>Tug</option>
      <option>SAR</option>
      <option>Pleasure</option>
      <option>Dredging</option>
      <option>Law enforcement</option>
      <option>Pilot</option>
      <option>Fishing</option>
      <option>Diving</option>
      <option>Spare 2</option>
      <option>Undefined</option>
  </select>
</form>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import GeoJSON from '../src/ol/format/GeoJSON.js';
import HeatmapLayer from '../src/ol/layer/Heatmap.js';
import TileLayer from '../src/ol/layer/Tile.js';
import {fromLonLat} from '../src/ol/proj.js';
import StadiaMaps from '../src/ol/source/StadiaMaps.js';
import VectorSource from '../src/ol/source/Vector.js';

const blur = document.getElementById('blur');
const radius = document.getElementById('radius');

const heatmap = new HeatmapLayer({
  source: new VectorSource({
    url: 'data/geojson/ship-trajectories.json',
    format: new GeoJSON(),
    attributions: 'Danish Maritime Authority',
  }),
  blur: ['/', ['var', 'blur'], 2],
  radius: ['/', ['var', 'radius'], 2],
  variables: {
    blur: parseInt(blur.value, 10),
    radius: parseInt(radius.value, 10),
    shipType: 'All',
  },
  filter: [
    'any',
    ['==', ['var', 'shipType'], 'All'],
    ['==', ['var', 'shipType'], ['get', 'ShipType']],
  ],
  weight: () => 0.1,
});

const raster = new TileLayer({
  source: new StadiaMaps({
    layer: 'alidade_smooth_dark',
  }),
});

const map = new Map({
  layers: [raster, heatmap /*vector*/],
  target: 'map',
  view: new View({
    center: fromLonLat([11.86, 57.67]),
    zoom: 12,
  }),
});

blur.addEventListener('input', function () {
  heatmap.updateStyleVariables({blur: parseInt(blur.value, 10)});
});

radius.addEventListener('input', function () {
  heatmap.updateStyleVariables({radius: parseInt(radius.value, 10)});
});

const shipTypeSelect = document.getElementById('shiptype-filter');
shipTypeSelect.addEventListener('input', function () {
  heatmap.updateStyleVariables({shipType: shipTypeSelect.value});
  map.render();
});
```
