# geozarr-sparse

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/geozarr-sparse.html`

## 页面

```html
---
layout: example.html
title: GeoZarr Resampling
shortdesc: A GeoZarr source displaying Sentinel-2 imagery with resampling.
docs: >
  The GeoZarr dataset used in this example doesn't have all bands available at all zoom levels. When
  this is the case, band data from the nearest resolution level will be resampled in composing a
  data tile. The example shows a false-color composite composed of blue (`b02`), green (`b03`), and
  short-wave infrared (`b11`) data. The short-wave infrared data is only available to 20 m
  resolution. The visible blue and green bands are available at 10 m resolution. When the map is
  zoomed in beyond 20 meters per pixel, the highest resolution short-wave infrared data is fetched,
  resampled, and composed together with the higher resolution visible bands.
tags: "zarr, geozarr, sentinel-2"
experimental: true
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import {
  getView,
  withExtentCenter,
  withHigherResolutions,
} from '../src/ol/View.js';
import Link from '../src/ol/interaction/Link.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import GeoZarr from '../src/ol/source/GeoZarr.js';
import OSM from '../src/ol/source/OSM.js';

const source = new GeoZarr({
  url: 'https://s3.explorer.eopf.copernicus.eu/esa-zarr-sentinel-explorer-fra/tests-output/sentinel-2-l2a/S2B_MSIL2A_20260120T125339_N0511_R138_T27VWL_20260120T131151.zarr/measurements/reflectance',
  bands: ['b11', 'b03', 'b02'],
});

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
    new TileLayer({
      style: {
        gamma: 1.5,
        color: [
          'color',
          ['interpolate', ['linear'], ['band', 1], 0, 0, 0.5, 255],
          ['interpolate', ['linear'], ['band', 2], 0, 0, 0.5, 255],
          ['interpolate', ['linear'], ['band', 3], 0, 0, 0.5, 255],
        ],
      },
      source,
    }),
  ],
  target: 'map',
  view: getView(source, withHigherResolutions(2), withExtentCenter()),
});

map.addInteraction(new Link());
```
