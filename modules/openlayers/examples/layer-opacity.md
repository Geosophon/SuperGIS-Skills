# layer-opacity

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/layer-opacity.html`

## 页面

```html
---
layout: example.html
title: Layer Opacity
shortdesc: Adjust layer opacity based on user input
docs: >
  The `layer.setOpacity()` method can be called to adjust the opacity of a layer.
tags: "opacity"
---
<div id="map" class="map"></div>
<label>
  Layer opacity
  <input id="opacity-input" type="range" min="0" max="1" step="0.01" value="1" />
  <span id="opacity-output"></span>
</label>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import ImageTile from '../src/ol/source/ImageTile.js';
import OSM from '../src/ol/source/OSM.js';

const key = 'YOUR_TOKEN';

const imagery = new TileLayer({
  className: 'ol-layer-imagery',
  source: new ImageTile({
    attributions:
      '<a href="https://www.maptiler.com/copyright/" target="_blank">&copy; MapTiler</a> ',
    url: 'https://api.maptiler.com/maps/satellite/{z}/{x}/{y}.jpg?key=' + key,
    tileSize: 512,
    maxZoom: 20,
  }),
});

const osm = new TileLayer({
  source: new OSM(),
});

const map = new Map({
  layers: [imagery, osm],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});

const opacityInput = document.getElementById('opacity-input');
const opacityOutput = document.getElementById('opacity-output');
function update() {
  const opacity = parseFloat(opacityInput.value);
  osm.setOpacity(opacity);
  opacityOutput.innerText = opacity.toFixed(2);
}
opacityInput.addEventListener('input', update);
update();
```
