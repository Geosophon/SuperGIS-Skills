# link

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/link.html`

## 页面

```html
---
layout: example.html
title: Map Link
shortdesc: Synchronizing map state with the URL.
docs: >
  The `Link` interaction allows you to synchronize the map state with the URL.
  The view center, zoom level, and rotation will be reflected in the URL as you
  navigate around the map.  Layer visibility is also reflected in the URL.
  Reloading the page restores the map view state.

  The interaction can also be used to track other parts of your application state.
  For example, toggling the checkbox below updates the URL.  Navigating back through
  history will also update the state of the checkbox.
tags: "link, permalink, url, query, search, params"
---
<div id="map" class="map"></div>
<label>
  <input type="checkbox" id="example-checkbox">
  See the <code>example</code> search parameter update when toggling this checkbox.
</label>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Link from '../src/ol/interaction/Link.js';
import TileLayer from '../src/ol/layer/Tile.js';
import OSM from '../src/ol/source/OSM.js';

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
  ],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});

const link = new Link();

const exampleCheckbox = document.getElementById('example-checkbox');
exampleCheckbox.addEventListener('change', function () {
  if (exampleCheckbox.checked) {
    link.update('example', 'checked');
  } else {
    // updating to null will remove the param from the URL
    link.update('example', null);
  }
});

const initialValue = link.track('example', (newValue) => {
  exampleCheckbox.checked = newValue === 'checked';
});

exampleCheckbox.checked = initialValue === 'checked';

map.addInteraction(link);
```
