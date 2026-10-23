# cartodb

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/cartodb.html`

## 页面

```html
---
layout: example.html
title: CartoDB source example
shortdesc: Example of a cartodb map.
docs: >
  A simple example with an anonymous cartodb map
tags: "simple, openstreetmap, attribution"
resources:
  - https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css
---
<div id="map" class="map"></div>
<form class="row">
  <div class="col-auto">
    <div class="input-group">
      <label for="country-area" class="input-group-text">Show european countries larger than</label>
      <select id="country-area" class="form-select">
        <option value="0" default>0 ㎢</option>
        <option value="5000">5000 ㎢</option>
        <option value="10000">10000 ㎢</option>
        <option value="50000">50000 ㎢</option>
        <option value="100000">100000 ㎢</option>
      </select>
    </div>
  </div>
</form>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/Tile.js';
import CartoDB from '../src/ol/source/CartoDB.js';
import OSM from '../src/ol/source/OSM.js';

const mapConfig = {
  'layers': [
    {
      'type': 'cartodb',
      'options': {
        'cartocss_version': '2.1.1',
        'cartocss': '#layer { polygon-fill: #F00; }',
      },
    },
  ],
};

function setArea(n) {
  mapConfig.layers[0].options.sql =
    'select * from european_countries_e where area > ' + n;
}
const areaSelect = document.getElementById('country-area');
setArea(areaSelect.value);

const cartoDBSource = new CartoDB({
  account: 'documentation',
  config: mapConfig,
});

areaSelect.addEventListener('change', function () {
  setArea(this.value);
  cartoDBSource.setConfig(mapConfig);
});

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
    new TileLayer({
      source: cartoDBSource,
    }),
  ],
  target: 'map',
  view: new View({
    center: [8500000, 8500000],
    zoom: 2,
  }),
});
```
