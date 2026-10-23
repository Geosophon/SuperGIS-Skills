# stadia-maps

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/stadia-maps.html`

## 页面

```html
---
layout: example.html
title: Stadia Maps (Retina Tiles)
shortdesc: Example of retina/HiDPI layers with a Stadia Maps tile source.
docs: >
  Example showing the Alidade Smooth Dark theme from Stadia Maps, using the retina (HiDPI) tiles.
tags: "stadia-maps, retina, dark, hidpi"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/Tile.js';
import {fromLonLat} from '../src/ol/proj.js';
import StadiaMaps from '../src/ol/source/StadiaMaps.js';

const map = new Map({
  layers: [
    // NOTE: Layers from Stadia Maps do not require an API key for localhost development or most production
    // web deployments. See https://docs.stadiamaps.com/authentication/ for details.
    new TileLayer({
      source: new StadiaMaps({
        layer: 'alidade_smooth_dark',
        retina: true,
        // apiKey: 'OPTIONAL'
      }),
    }),
  ],
  target: 'map',
  view: new View({
    center: fromLonLat([24.750645, 59.444351]),
    zoom: 14,
  }),
});
```
