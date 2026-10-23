# wms-image-svg

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/wms-image-svg.html`

## 页面

```html
---
layout: example.html
title: WMS loader with SVG format
shortdesc: Using the WMS loader to use SVG images with an Image source.
docs: >
  The Image source can be configured with service specific loaders. By default, the loader returns the image
  as decoded `ImageBitmap`. When using the `ol/source/Image.load()` function instead, SVG images will scale during
  zooming, because they will be used as `HTMLImageElement` directly instead of an `ImageBitmap`.
tags: "wms, image, svg"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import {load} from '../src/ol/Image.js';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import ImageLayer from '../src/ol/layer/Image.js';
import TileLayer from '../src/ol/layer/Tile.js';
import ImageSource from '../src/ol/source/Image.js';
import OSM from '../src/ol/source/OSM.js';
import {createLoader} from '../src/ol/source/wms.js';

const layers = [
  new TileLayer({
    source: new OSM(),
  }),
  new ImageLayer({
    extent: [-13884991, 2870341, -7455066, 6338219],
    source: new ImageSource({
      loader: createLoader({
        url: 'https://ahocevar.com/geoserver/wms',
        params: {'LAYERS': 'topp:states', 'FORMAT': 'image/svg+xml'},
        ratio: 1,
        load: load,
      }),
    }),
  }),
];
const map = new Map({
  layers: layers,
  target: 'map',
  view: new View({
    center: [-10997148, 4569099],
    zoom: 4,
  }),
});
```
