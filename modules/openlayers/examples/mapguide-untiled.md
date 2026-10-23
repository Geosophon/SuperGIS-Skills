# mapguide-untiled

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/mapguide-untiled.html`

## 页面

```html
---
layout: example.html
title: MapGuide Untiled
shortdesc: Example of a untiled MapGuide map.
docs: >
  Example of a untiled MapGuide map.
tags: "mapguide"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import ImageLayer from '../src/ol/layer/Image.js';
import ImageMapGuide from '../src/ol/source/ImageMapGuide.js';

const mdf = 'Library://Samples/Sheboygan/Maps/Sheboygan.MapDefinition';
const agentUrl = 'https://mikenunn.net/mapguide/mapagent/mapagent.fcgi?';
const bounds = [
  -87.865114442365922, 43.665065564837931, -87.595394059497067,
  43.823852564430069,
];
const map = new Map({
  layers: [
    new ImageLayer({
      extent: bounds,
      source: new ImageMapGuide({
        projection: 'EPSG:4326',
        url: agentUrl,
        useOverlay: false,
        metersPerUnit: 111319.4908, //value returned from mapguide
        params: {
          MAPDEFINITION: mdf,
          FORMAT: 'PNG',
          VERSION: '3.0.0',
          USERNAME: 'YOUR_USERNAME',
          PASSWORD: 'YOUR_PASSWORD',
        },
        ratio: 2,
      }),
    }),
  ],
  target: 'map',
  view: new View({
    center: [-87.7302542509315, 43.744459064634],
    projection: 'EPSG:4326',
    zoom: 12,
  }),
});
```
