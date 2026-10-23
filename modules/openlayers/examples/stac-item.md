# stac-item

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/stac-item.html`

## 页面

```html
---
layout: example.html
title: STAC support
shortdesc: Rendering a STAC Item with geometry and COG.
docs: >
  This example uses the npm package [`ol-stac`](https://moregeo-it.github.io/ol-stac/) which
  adds [STAC](https://stacspec.org) support to OpenLayers.

  It can for example show geometries and assets from SpatioTemporal Asset Catalog (STAC) Items as a layer group.

  For more examples visit <https://moregeo-it.github.io/ol-stac/en/latest/examples/>.
tags: "stac, geotiff, cog, layergroup"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import STAC from 'ol-stac';
import proj4 from 'proj4';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import {register} from '../src/ol/proj/proj4.js';
import OSM from '../src/ol/source/OSM.js';

register(proj4); // required to support source reprojection

const layer = new STAC({
  url: 'https://s3.us-west-2.amazonaws.com/sentinel-cogs/sentinel-s2-l2a-cogs/10/T/ES/2022/7/S2A_10TES_20220726_0_L2A/S2A_10TES_20220726_0_L2A.json',
});

const background = new TileLayer({
  source: new OSM(),
});

const map = new Map({
  target: 'map',
  layers: [background, layer],
  view: new View({
    center: [0, 0],
    zoom: 0,
  }),
});

layer.on('sourceready', () => {
  const view = map.getView();
  view.fit(layer.getExtent());
});
```
