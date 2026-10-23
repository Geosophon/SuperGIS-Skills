# navigation-controls

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/navigation-controls.html`

## 页面

```html
---
layout: example.html
title: Navigation Controls
shortdesc: Shows how to add navigation controls.
docs: >
  <p>This example shows how to use the <code>ol/control/ZoomToExtent</code> control.</p>
  <p>The following navigation controls are added to the map:</p>
  <ul>
    <li><code>ol/control/Zoom</code> (added by default)</li>
    <li><code>ol/control/ZoomToExtent</code></li>
  </ul>
tags: "control, navigation, extent"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import ZoomToExtent from '../src/ol/control/ZoomToExtent.js';
import {defaults as defaultControls} from '../src/ol/control/defaults.js';
import TileLayer from '../src/ol/layer/Tile.js';
import OSM from '../src/ol/source/OSM.js';

const map = new Map({
  controls: defaultControls().extend([
    new ZoomToExtent({
      extent: [
        813079.7791264898, 5929220.284081122, 848966.9639063801,
        5936863.986909639,
      ],
    }),
  ]),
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
```
