# cog-math-multisource

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/cog-math-multisource.html`

## 页面

```html
---
layout: example.html
title: NDVI+NDWI from two 16-bit COGs
shortdesc: Calculating NDVI+NDWI as green and blue values.
docs: >
  The GeoTIFF layer in this example calculates the Normalized Difference Vegetation Index (NDVI)
  and Normalized Difference Water Index (NDWI) from two cloud-optimized Sentinel 2 GeoTIFFs: one
  with 10 m resolution and red and a near infrared bands, and one with 60 m resolution and a short
  wave infrared channel. The NDVI is shown as green, the NDWI as blue. The 4th band is the alpha
  band, which gets added when a source has a `nodata` value configured.
tags: "cog, ndvi, ndwi, sentinel, geotiff"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import GeoTIFF from '../src/ol/source/GeoTIFF.js';

const source = new GeoTIFF({
  sources: [
    {
      url: 'https://cloudlessdownloads.eox.at/api/public/dl/jvu06wnt/OpenLayers_Sentinel-2_samples/R10m.tif',
      bands: [3, 4],
      nodata: 0,
    },
    {
      url: 'https://cloudlessdownloads.eox.at/api/public/dl/jvu06wnt/OpenLayers_Sentinel-2_samples/R60m.tif',
      bands: [9],
      nodata: 0,
    },
  ],
  normalize: false,
});
source.setAttributions(
  "<a href='https://s2maps.eu'>Sentinel-2 cloudless</a> by <a href='https://eox.at/'>EOX IT Services GmbH</a> (Contains modified Copernicus Sentinel data 2019)",
);

const ndvi = [
  '/',
  ['-', ['band', 2], ['band', 1]],
  ['+', ['band', 2], ['band', 1]],
];

const ndwi = [
  '/',
  ['-', ['band', 3], ['band', 1]],
  ['+', ['band', 3], ['band', 1]],
];

const map = new Map({
  target: 'map',
  layers: [
    new TileLayer({
      style: {
        color: [
          'case',
          [
            'any',
            ['==', ['band', 1], 0],
            ['==', ['band', 2], 0],
            ['==', ['band', 3], 0],
          ],
          [0, 0, 0, 0],
          [
            'color',
            // red: | NDVI - NDWI |
            ['*', 255, ['abs', ['-', ndvi, ndwi]]],
            // green: NDVI
            ['*', 255, ndvi],
            // blue: NDWI
            ['*', 255, ndwi],
          ],
        ],
      },
      source,
    }),
  ],
  view: new View({
    center: [1447120, 6165360],
    zoom: 11,
  }),
});
```
