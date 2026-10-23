# lazy-source

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/lazy-source.html`

## 页面

```html
---
layout: example.html
title: Lazy Source
shortdesc: Example of setting a layer source after construction.
docs: >
  <p>Typically, the source for a layer is provided to the layer constructor.
  If you need to set a layer source after construction, this can be
  done with the <code>layer.setSource()</code> method.</p>
  <p>The layer in the map above is constructed with no source.  Use the
  links below to set/unset the layer source.  A layer is not rendered
  until its source is set.</p>
tags: "source"
---
<div id="map" class="map"></div>
<button id="set-source" class="code">layer.setSource(source)</button>
<button id="unset-source" class="code">layer.setSource(null)</button>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/Tile.js';
import OSM from '../src/ol/source/OSM.js';

const source = new OSM();

const layer = new TileLayer();

const map = new Map({
  layers: [layer],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});

document.getElementById('set-source').onclick = function () {
  layer.setSource(source);
};

document.getElementById('unset-source').onclick = function () {
  layer.setSource(null);
};
```
