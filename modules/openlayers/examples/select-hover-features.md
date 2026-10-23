# select-hover-features

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/select-hover-features.html`

## 页面

```html
---
layout: example.html
title: Select Features by Hover
shortdesc: Example of selecting features by hovering.
docs: >
  In this example, the Select interaction reacts to the pointermove event for selection
tags: "select, vector"
---
<div id="map" class="map"></div>
<span id="status">&nbsp;</span>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import {pointerMove} from '../src/ol/events/condition.js';
import GeoJSON from '../src/ol/format/GeoJSON.js';
import Select from '../src/ol/interaction/Select.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import VectorSource from '../src/ol/source/Vector.js';
import Fill from '../src/ol/style/Fill.js';
import Stroke from '../src/ol/style/Stroke.js';
import Style from '../src/ol/style/Style.js';

const style = new Style({
  fill: new Fill({
    color: '#eeeeee',
  }),
});

function colorStyle(style) {
  return function (f) {
    style.getFill().setColor(f.get('COLOR') || '#eeeeee');
    return style;
  };
}

const vector = new VectorLayer({
  source: new VectorSource({
    url: 'https://openlayers.org/data/vector/ecoregions.json',
    format: new GeoJSON(),
  }),
  background: 'white',
  style: colorStyle(style),
});

const map = new Map({
  layers: [vector],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});

const selectStyle = new Style({
  fill: new Fill({
    color: '#eeeeee',
  }),
  stroke: new Stroke({
    color: 'rgba(255, 255, 255, 0.7)',
    width: 2,
  }),
});

const status = document.getElementById('status');
const select = new Select({
  condition: pointerMove,
  style: colorStyle(selectStyle),
});
map.addInteraction(select);

select.on('select', function (e) {
  if (e.selected.length > 0) {
    status.innerHTML = e.selected[0].get('ECO_NAME');
  } else {
    status.innerHTML = '&nbsp;';
  }
});
```
