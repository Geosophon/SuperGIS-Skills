# mapbox-vector-layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/mapbox-vector-layer.html`

## 页面

```html
---
layout: example.html
title: Mapbox Vector Layer
shortdesc: Rendering a layer with a Mapbox-hosted style.
docs: >
  The MapboxVector layer from the [ol-mapbox-style](https://github.com/openlayers/ol-mapbox-style/)
  package allows you to create a layer based on a Mapbox-hosted style using a single
  vector source. If your style uses more than one source, use the `source` property to choose a single
  vector source. Use the `layers` property if you only want to render a subset of the style's layers
  (provided they all share the same source).
tags: "mapbox, studio, vector, tiles"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import {MapboxVectorLayer} from 'ol-mapbox-style';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';

const map = new Map({
  target: 'map',
  layers: [
    new MapboxVectorLayer({
      styleUrl: 'mapbox://styles/mapbox/bright-v9',
      accessToken:
        'YOUR_TOKEN',
    }),
  ],
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});
```
