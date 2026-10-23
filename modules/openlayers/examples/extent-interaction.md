# extent-interaction

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/extent-interaction.html`

## 页面

```html
---
layout: example.html
title: Extent Interaction
shortdesc: Using an Extent interaction to draw an extent.
docs: >
  <p>This example shows how to use an <code>Extent</code> interaction to draw a modifiable extent.</p>
  <p>Use <code>Shift+Drag</code> to draw an extent. 
    <code>Shift+Drag</code> on the corners or edges of the extent to resize it. <code>Shift+Click</code> off the extent to remove it.
  </p>
tags: "Extent, interaction, box"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import {shiftKeyOnly} from '../src/ol/events/condition.js';
import ExtentInteraction from '../src/ol/interaction/Extent.js';
import TileLayer from '../src/ol/layer/Tile.js';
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

const extent = new ExtentInteraction({condition: shiftKeyOnly});
map.addInteraction(extent);
```
