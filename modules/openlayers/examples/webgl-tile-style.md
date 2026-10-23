# webgl-tile-style

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/webgl-tile-style.html`

## 页面

```html
---
layout: example.html
title: WebGL Tile Layer Styles
shortdesc: Styling raster tiles with WebGL.
docs: >
  The `style` property of a WebGL tile layer can be used to adjust properties like
  `exposure`, `contrast`, and `saturation`.  Typically those values would be set to
  numeric constants to apply a filter to imagery.  In this example, the style properties
  are set to variables that can be updated based on application state.  Adjusting the
  sliders results in a call to `layer.updateStyleVariables()` to use new values for the
  associated style properties.
tags: "webgl, style"
---
<div id="map" class="map"></div>
<div id="controls">
  <label>
    <input id="exposure" type="range" min="-0.5" max="0.5" step="0.01">
    <br>exposure <span id="exposure-value"></span>
  </label>
  <label>
    <input id="contrast" type="range" min="-0.5" max="0.5" step="0.01">
    <br>contrast <span id="contrast-value"></span>
  </label>
  <label>
    <input id="saturation" type="range" min="-0.5" max="0.5" step="0.01">
    <br>saturation <span id="saturation-value"></span>
  </label>
</div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import ImageTile from '../src/ol/source/ImageTile.js';

const key = 'YOUR_TOKEN';
const attributions =
  '<a href="https://www.maptiler.com/copyright/" target="_blank">&copy; MapTiler</a> ' +
  '<a href="https://www.openstreetmap.org/copyright" target="_blank">&copy; OpenStreetMap contributors</a>';

const variables = {
  exposure: 0,
  contrast: 0,
  saturation: 0,
};

const layer = new TileLayer({
  style: {
    exposure: ['var', 'exposure'],
    contrast: ['var', 'contrast'],
    saturation: ['var', 'saturation'],
    variables: variables,
  },
  source: new ImageTile({
    attributions: attributions,
    url: 'https://api.maptiler.com/maps/satellite/{z}/{x}/{y}.jpg?key=' + key,
    tileSize: 512,
    maxZoom: 20,
  }),
});

const map = new Map({
  target: 'map',
  layers: [layer],
  view: new View({
    center: [0, 0],
    zoom: 0,
  }),
});

let variable;
for (variable in variables) {
  const name = variable;
  const element = document.getElementById(name);
  const value = variables[name];
  element.value = value.toString();
  document.getElementById(name + '-value').innerText = value.toFixed(2);
  element.addEventListener('input', function (event) {
    const value = parseFloat(event.target.value);
    document.getElementById(name + '-value').innerText = value.toFixed(2);
    layer.updateStyleVariables({[name]: value});
  });
}
```
