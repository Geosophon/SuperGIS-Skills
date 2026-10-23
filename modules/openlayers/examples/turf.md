# turf

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/turf.html`

## 页面

```html
---
layout: example.html
title: turf.js
shortdesc: Example on how to use turf.js with OpenLayers.
docs: >
  Example showing the integration of <a href="https://turfjs.org/">turf.js</a>
  with OpenLayers. The turf.js function <code>along</code> is used to
  display a marker every 200 meters along a street.
tags: "vector, turfjs, along, distance"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import {along} from '@turf/along';
import {length} from '@turf/length';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import GeoJSON from '../src/ol/format/GeoJSON.js';
import TileLayer from '../src/ol/layer/Tile.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import {fromLonLat} from '../src/ol/proj.js';
import OSM from '../src/ol/source/OSM.js';
import VectorSource from '../src/ol/source/Vector.js';

const source = new VectorSource();
fetch('data/geojson/roads-seoul.geojson')
  .then(function (response) {
    return response.json();
  })
  .then(function (json) {
    const format = new GeoJSON();
    const features = format.readFeatures(json);
    const street = features[0];

    // convert to a turf.js feature
    const turfLine = format.writeFeatureObject(street);

    // show a marker every 200 meters
    const distance = 0.2;

    // get the line length in kilometers
    const lineLength = length(turfLine, {units: 'kilometers'});
    for (let i = 1; i <= lineLength / distance; i++) {
      const turfPoint = along(turfLine, i * distance, {units: 'kilometers'});

      // convert the generated point to a OpenLayers feature
      const marker = format.readFeature(turfPoint);
      marker.getGeometry().transform('EPSG:4326', 'EPSG:3857');
      source.addFeature(marker);
    }

    street.getGeometry().transform('EPSG:4326', 'EPSG:3857');
    source.addFeature(street);
  });
const vectorLayer = new VectorLayer({
  source: source,
});

const rasterLayer = new TileLayer({
  source: new OSM(),
});

const map = new Map({
  layers: [rasterLayer, vectorLayer],
  target: document.getElementById('map'),
  view: new View({
    center: fromLonLat([126.980366, 37.52654]),
    zoom: 15,
  }),
});
```
