# mapserver-wms

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/mapserver-wms.html`

## 页面

```html
---
layout: example.html
title: MapServer WMS
shortdesc: Example of a MapServer WMS map.
docs: >
  Example of a map generated using a [MapServer WMS](https://mapserver.org/ogc/wms_server.html), with an `ImageSource` and a `createLoader`
  function. <br /><br />
  You only need to set `serverType` if `hidpi` is `true`. On high-DPI screens, OpenLayers automatically calculates the 
  map's `pixelRatio` and sends an additional [MAP_RESOLUTION](https://mapserver.org/ogc/wms_server.html#vendor-specific-wms-parameters) parameter
  to MapServer to ensure fonts and symbols render correctly.

tags: "mapserver, wms, image"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import ImageLayer from '../src/ol/layer/Image.js';
import ImageSource from '../src/ol/source/Image.js';
import {createLoader} from '../src/ol/source/wms.js';

const layer = new ImageLayer({
  source: new ImageSource({
    loader: createLoader({
      url: 'https://demo.mapserver.org/cgi-bin/wms?',
      params: {
        LAYERS: ['bluemarble,country_bounds,cities'],
        VERSION: '1.3.0',
        FORMAT: 'image/png',
      },
      projection: 'EPSG:4326',
      // note serverType only needs to be set when hidpi is true
      hidpi: true,
      serverType: 'mapserver',
    }),
  }),
});

const map = new Map({
  layers: [layer],
  target: 'map',
  view: new View({
    projection: 'EPSG:4326',
    center: [0, 0],
    zoom: 2,
  }),
});
```
