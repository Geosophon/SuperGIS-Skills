# hit-tolerance

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/hit-tolerance.html`

## 页面

```html
---
layout: example.html
title: Hit Tolerance
shortdesc: Example using the hitTolerance parameter.
docs: >
  By default, the map.forEachFeatureAtPixel() function only considers features that are directly under the provided
  pixel. This can make it difficult to interact with features on touch devices. To consider features within some
  distance of the provided pixel, use the hitTolerance option. For example,
  map.forEachFeatureAtPixel(pixel, callback, {hitTolerance: 3}) will call the callback with all features that are
  within three pixels of the provided pixel.
tags: "hitTolerance"
---
<div id="map" class="map"></div>
<span id="status">Try to click the line in the map.</span>
<form>
  <label for="hitTolerance">Hit tolerance for selecting features: &nbsp;</label>
  <select id="hitTolerance">
    <option value="0" selected>0 Pixels</option>
    <option value="5">5 Pixels</option>
    <option value="10">10 Pixels</option>
  </select>
  &nbsp; Area: &nbsp;
  <canvas id="circle" style="vertical-align: middle"></canvas>
</form>
```

## 脚本

```js
import Feature from '../src/ol/Feature.js';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import LineString from '../src/ol/geom/LineString.js';
import TileLayer from '../src/ol/layer/Tile.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import OSM from '../src/ol/source/OSM.js';
import VectorSource from '../src/ol/source/Vector.js';
import Stroke from '../src/ol/style/Stroke.js';
import Style from '../src/ol/style/Style.js';

const raster = new TileLayer({
  source: new OSM(),
});

const style = new Style({
  stroke: new Stroke({
    color: 'black',
    width: 1,
  }),
});

const feature = new Feature(
  new LineString([
    [-4000000, 0],
    [4000000, 0],
  ]),
);

const vector = new VectorLayer({
  source: new VectorSource({
    features: [feature],
  }),
  style: style,
});

const map = new Map({
  layers: [raster, vector],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});

let hitTolerance;

const statusElement = document.getElementById('status');

map.on('singleclick', function (e) {
  let hit = false;
  map.forEachFeatureAtPixel(
    e.pixel,
    function () {
      hit = true;
    },
    {
      hitTolerance: hitTolerance,
    },
  );
  if (hit) {
    style.getStroke().setColor('green');
    statusElement.innerHTML = 'A feature got hit!';
  } else {
    style.getStroke().setColor('black');
    statusElement.innerHTML = 'No feature got hit.';
  }
  feature.changed();
});

const selectHitToleranceElement = document.getElementById('hitTolerance');
const circleCanvas = document.getElementById('circle');

const changeHitTolerance = function () {
  hitTolerance = parseInt(selectHitToleranceElement.value, 10);

  const size = 2 * hitTolerance + 2;
  circleCanvas.width = size;
  circleCanvas.height = size;
  const ctx = circleCanvas.getContext('2d');
  ctx.clearRect(0, 0, size, size);
  ctx.beginPath();
  ctx.arc(
    hitTolerance + 1,
    hitTolerance + 1,
    hitTolerance + 0.5,
    0,
    2 * Math.PI,
  );
  ctx.fill();
  ctx.stroke();
};

selectHitToleranceElement.onchange = changeHitTolerance;
changeHitTolerance();
```
