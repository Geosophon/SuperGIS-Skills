# icon-repeat

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/icon-repeat.html`

## 页面

```html
---
layout: example.html
title: Icon Repeat
shortdesc: Example of repeating an icon along a line, rotated to follow the line.
docs: >
  Example of using `placement: 'line'` and `repeat` on an `Icon` style to draw
  the icon repeatedly along a line string, rotated to follow the local
  direction of the line. Draw a line string to see the icon placed and
  rotated along it interactively.
tags: "icon, line, vector, draw, rotation, repeat"
---
<div id="map" class="map"></div>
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
import Icon from '../src/ol/style/Icon.js';
import Stroke from '../src/ol/style/Stroke.js';
import Style from '../src/ol/style/Style.js';

const raster = new TileLayer({
  source: new OSM(),
});

const source = new VectorSource();

const vector = new VectorLayer({
  source: source,
  style: new Style({
    stroke: new Stroke({
      color: '#ffcc33',
      width: 2,
    }),
    image: new Icon({
      src: 'data/arrow.png',
      rotateWithView: true,
      placement: 'line',
      repeat: 50,
    }),
  }),
});

const map = new Map({
  layers: [raster, vector],
  target: 'map',
  view: new View({
    center: [-11000000, 4600000],
    zoom: 4,
  }),
});

map.addInteraction(
  new Draw({
    source: source,
    type: 'LineString',
  }),
);
```
