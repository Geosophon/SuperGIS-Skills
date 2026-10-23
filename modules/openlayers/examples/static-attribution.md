# static-attribution

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/static-attribution.html`

## 页面

```html
---
layout: example.html
title: Static Attribution
shortdesc: Example of an attributions control with a static attribution
docs: >
  This example shows how to add an attribution that never disappears from the map. 
  It works by passing a static string or HTML string into the attribution options, which is not linked to the layers. 
  Click the 'Toggle layer' button to show that, even with no layers on, the static attribution remains on screen.
tags: "attributions, openstreetmap"
---
<div id="map" class="map"></div>

<button id="toggleLayerButton">Toggle layer</button>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Attribution from '../src/ol/control/Attribution.js';
import {defaults as defaultControls} from '../src/ol/control/defaults.js';
import TileLayer from '../src/ol/layer/Tile.js';
import OSM from '../src/ol/source/OSM.js';

const attribution = new Attribution({
  collapsible: false,
  attributions: `<a href="https://openlayers.org">I'm a static attribution. I never disappear</a>`,
});
const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
  ],
  controls: defaultControls({attribution: false}).extend([attribution]),
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});

document.getElementById('toggleLayerButton').addEventListener('click', () => {
  map.getLayers().forEach((l) => {
    l.setVisible(l.getVisible() ? false : true);
  });
});
```
