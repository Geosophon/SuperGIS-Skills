# min-max-resolution

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/min-max-resolution.html`

## 页面

```html
---
layout: example.html
title: Layer Min/Max Resolution
shortdesc: Show/hide layers depending on current view resolution.
docs: >
  <p>Zoom in twice: the MapBox layer should hide and the OSM layer should be shown.</p>
  <p>If you continue to zoom in, you'll see the OSM layer also disappear.</p>
  <p>The rendering of the layers are here controlled using minResolution and maxResolution options.</p>
tags: "minResolution, maxResolution, resolution"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/Tile.js';
import OSM from '../src/ol/source/OSM.js';
import TileJSON from '../src/ol/source/TileJSON.js';

const key =
  'YOUR_TOKEN';

/**
 * Create the map.
 */
const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
      minResolution: 200,
      maxResolution: 2000,
    }),
    new TileLayer({
      source: new TileJSON({
        url:
          'https://api.tiles.mapbox.com/v4/mapbox.natural-earth-hypso-bathy.json?secure&access_token=' +
          key,
        crossOrigin: 'anonymous',
      }),
      minResolution: 2000,
      maxResolution: 20000,
    }),
  ],
  target: 'map',
  view: new View({
    center: [653600, 5723680],
    zoom: 5,
  }),
});
```
