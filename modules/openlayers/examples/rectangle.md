# rectangle

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/rectangle.html`

## 页面

```html
---
layout: example.html
title: Rectangle
shortdesc: Renders a rectangle on a map.
docs: >
  A simple map with an OSM basemap and a rectangular polygon feature (e.g. a bounding box).
tags: "simple, geometry, rectangle, box, bbox, polygon"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Feature from '../src/ol/Feature.js';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import {fromExtent} from '../src/ol/geom/Polygon.js';
import TileLayer from '../src/ol/layer/Tile.js';
import VectorLayer from '../src/ol/layer/Vector.js';
import OSM from '../src/ol/source/OSM.js';
import VectorSource from '../src/ol/source/Vector.js';

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
    new VectorLayer({
      source: new VectorSource({
        features: [
          new Feature(
            // Here a `Geometry` is expected, e.g. a `Polygon`, which has a handy function to create a rectangle from bbox coordinates
            fromExtent([-1000000, 5000000, 3000000, 7000000]), // minX, minY, maxX, maxY
          ),
        ],
      }),
    }),
  ],
  target: 'map',
  view: new View({
    center: [1000000, 6000000],
    zoom: 4,
  }),
});
```
