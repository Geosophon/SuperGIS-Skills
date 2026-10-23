# extent-interaction-modify

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/extent-interaction-modify.html`

## 页面

```html
---
layout: example.html
title: Modify an extent
shortdesc: Using the Extent interaction to modify an extent.
docs: >
  <p>This example shows how to use an <code>Extent</code> interaction to modify a given extent, by moving its corners or edges.</p>
tags: "Extent, interaction, box, bbox, modify, resize"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import {never} from '../src/ol/events/condition.js';
import ExtentInteraction from '../src/ol/interaction/Extent.js';
import TileLayer from '../src/ol/layer/Tile.js';
import {transformExtent} from '../src/ol/proj.js';
import OSM from '../src/ol/source/OSM.js';

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
  ],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});

const extent = new ExtentInteraction({
  extent: transformExtent([-10, -10, 10, 10], 'EPSG:4326', 'EPSG:3857'),
  createCondition: never, // do not create a new extent on pointer down
  drag: true, // drag existing extent
  boxStyle: {
    'fill-color': 'rgba(255, 255, 255, 0.4)',
    'stroke-color': '#3399CC',
    'stroke-width': 1.25,
  },
});
map.addInteraction(extent);
```
