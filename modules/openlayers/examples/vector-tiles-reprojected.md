# vector-tiles-reprojected

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/vector-tiles-reprojected.html`

## 页面

```html
---
layout: example.html
title: Vector tiles reprojected

shortdesc: Example showing vector tiles in EPSG:4326, reprojected to a polar projection.
docs: >
  Vector tile layers can be reprojected to other projections. This example shows vector tiles in geographic coordinates (EPSG:4326) reprojected to North Pole Lambert Azimuthal Equal Area (ESRI:102017).
  For polar regions, vector tiles in geographic coordinates are recommended, because Web Mercator tiles do not work beyond 85° North and South.
  <br>
  <br>
  **Note**: Make sure to get your own API key at https://www.maptiler.com/cloud/ when using this example. No map will be visible when the API key has expired.
tags: "vector tiles, tile, mapbox, maplibre, ol-mapbox-style, reprojection"
---
<div id="map" class="map" style="background:none;"></div>
```

## 脚本

```js
import {applyBackground, applyStyle} from 'ol-mapbox-style';
import proj4 from 'proj4';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import VectorTileLayer from '../src/ol/layer/VectorTile.js';
import {fromLonLat} from '../src/ol/proj.js';
import {register} from '../src/ol/proj/proj4.js';
import VectorTileSource from '../src/ol/source/VectorTile.js';
import {createXYZ} from '../src/ol/tilegrid.js';

// Register proj4 definition for North Pole Lambert Azimuthal Equal Area
proj4.defs(
  'ESRI:102017',
  '+proj=laea +lat_0=90 +lon_0=0 +x_0=0 +y_0=0 +datum=WGS84 +units=m +no_defs +type=crs',
);
register(proj4);

const key = 'YOUR_TOKEN';
const url = 'https://api.maptiler.com/maps/basic-4326/style.json?key=' + key;

const layer = new VectorTileLayer({
  declutter: true,
  source: new VectorTileSource({
    projection: 'EPSG:4326',
    // Match the server resolutions
    tileGrid: createXYZ({
      extent: [-180, -90, 180, 90],
      tileSize: 512,
      maxResolution: 180 / 512,
      maxZoom: 13,
    }),
  }),
});
applyStyle(layer, url);
applyBackground(layer, url);

const map = new Map({
  target: 'map',
  layers: [layer],
  view: new View({
    projection: 'ESRI:102017',
    minZoom: 3,
    zoom: 4,
    center: fromLonLat([0, 90], 'ESRI:102017'),
  }),
});
```
