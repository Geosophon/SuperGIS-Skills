# ogc-maps

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/ogc-maps.html`

## 页面

```html
---
layout: example.html
title: OGC Maps
shortdesc: Rendering maps from an OGC API – Maps service.
docs: >
  The <a href="https://ogcapi.ogc.org/maps/">OGC API – Maps</a> specification describes how a service can provide maps.
tags: "ogc"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import ImageLayer from '../src/ol/layer/Image.js';
import OGCMap from '../src/ol/source/OGCMap.js';

const map = new Map({
  target: 'map',
  layers: [
    new ImageLayer({
      source: new OGCMap({
        url: 'https://maps.gnosis.earth/ogcapi/collections/blueMarble/map',
      }),
    }),
  ],
  view: new View({
    center: [0, 0],
    zoom: 4,
  }),
});
```
