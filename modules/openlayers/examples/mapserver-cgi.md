# mapserver-cgi

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/mapserver-cgi.html`

## 页面

```html
---
layout: example.html
title: MapServer CGI
shortdesc: Example of a MapServer CGI map.
docs: >
  Example of a map generated using the MapServer [CGI Controls](https://mapserver.org/cgi/controls.html).
  The CGI interface allows testing a Mapfile without having to configure WMS services. The Mapfile
  used in this example can be seen [here](https://demo.mapserver.org/itasca_legend/itasca3.txt).

  It is **strongly** recommended to configure MapServer to serve WMS and use the OpenLayers
  [WMS loader](mapserver-wms.html), rather than this older CGI approach.
tags: "mapserver, cgi"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import {getCenter} from '../src/ol/extent.js';
import ImageLayer from '../src/ol/layer/Image.js';
import ImageSource from '../src/ol/source/Image.js';
import {createLoader} from '../src/ol/source/mapserver.js';

const mapserverUrl = 'https://demo.mapserver.org/cgi-bin/mapserv?';
const bounds = [388039, 5234969, 500964, 5295764];
const mapServerLayer = new ImageLayer({
  extent: bounds,
  source: new ImageSource({
    loader: createLoader({
      url: mapserverUrl,
      params: {
        'map': '/mapserver/apps/itasca_legend/map/itasca3.map',
        'layers': 'boundaries water roads other cities',
      },
    }),
  }),
});

const map = new Map({
  layers: [mapServerLayer],
  target: 'map',
  view: new View({
    center: getCenter(bounds),
    zoom: 10,
  }),
});
```
