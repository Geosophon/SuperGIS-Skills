# sentinel-hub-custom-format

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/sentinel-hub-custom-format.html`

## 页面

```html
---
layout: example.html
title: Sentinel Hub Custom Format
shortdesc: Updating the format used by the Sentinel Hub source.
docs: >
  This example demonstrates how a custom format can be used to render tiles from Sentinel Hub.
  Select a format from the dropdown and click the update button to change the format.
  See the Sentinel Hub [Examples](https://docs.sentinel-hub.com/api/latest/data/sentinel-2-l2a/examples/#true-color-multi-part-reponse-different-formats-and-sampletype) for more information.
tags: "Sentinel Hub, process"
---
<div id="map" class="map"></div>
<form id="format-form">
  <label>Image format:
    <br>
    <select name="format" id="format">
      <option value="image/png">image/png</option>
      <option value="image/jpeg">image/jpeg</option>
      <option value="image/webp">image/webp</option>
    </select>
  </label>
  <input type="submit" value="update">
</form>
<dialog id="auth-dialog" open>
  <form method="dialog" id="auth-form">
    <label>Client id
      <br>
      <input type="text" name="id" autofocus value="fa02a066-fc80-4cb4-af26-aae0af26cbf1">
    </label>
    <label>Client secret
      <br>
      <input type="password" name="secret" value="rate_limit_secret">
    </label>
    <input type="submit" value="show map">
  </form>
</dialog>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import {useGeographic} from '../src/ol/proj.js';
import SentinelHub from '../src/ol/source/SentinelHub.js';

useGeographic();

const source = new SentinelHub({
  data: [
    {
      type: 'sentinel-2-l2a',
      dataFilter: {
        timeRange: {
          from: '2024-05-30T00:00:00Z',
          to: '2024-06-01T00:00:00Z',
        },
      },
    },
  ],
  evalscript: {
    setup: () => ({
      input: ['B12', 'B08', 'B04'],
      output: {bands: 3},
    }),
    evaluatePixel: (sample) => [
      2.5 * sample.B12,
      2 * sample.B08,
      2 * sample.B04,
    ],
  },
  format: 'image/png',
});

const map = new Map({
  layers: [new TileLayer({source})],
  target: 'map',
  view: new View({
    center: [-121.75, 46.85],
    zoom: 10,
    minZoom: 7,
    maxZoom: 13,
  }),
});

document.getElementById('auth-form').addEventListener('submit', (event) => {
  const clientId = event.target.elements['id'].value;
  const clientSecret = event.target.elements['secret'].value;
  source.setAuth({clientId, clientSecret});
});

const format = document.getElementById('format');

function updateInputData() {
  source.setFormat(format.value);
}

format.addEventListener('change', () => updateInputData());
updateInputData();

source.on('change', () => {
  if (source.getState() === 'error') {
    alert(source.getError());
  }
});
```
