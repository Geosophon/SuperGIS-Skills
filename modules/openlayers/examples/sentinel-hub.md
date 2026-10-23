# sentinel-hub

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/sentinel-hub.html`

## 页面

```html
---
layout: example.html
title: Sentinel Hub
shortdesc: A tile source using the Sentinel Hub Processing API
docs: >
  This example renders a tile layer with a source that uses the Sentinel Hub [Processing API](https://docs.sentinel-hub.com/api/latest/api/process/) to generate tiles.
  The Processing API requires an access token.  The form above can be used to provide an OAuth client id and secret.
  The default client id and secret used in this example is severely rate limited. For the example to perform well,
  you should register for your own client id and secret.
  With this information, the source will fetch an access token.  If an access token is fetched by other means, the `source.setAuth()`
  method can be called the token directly.  See the Sentinel Hub [authentication documentation](https://docs.sentinel-hub.com/api/latest/api/overview/authentication/) for details.

  <p>
    See these other examples for details on the following:
    <ul>
      <li>
        <a href="./sentinel-hub-date-picker.html">Sentinel Hub Date Picker</a>
        &mdash; calling <code>source.setData()</code> to update the time range for the input data.
      </li>
      <li>
        <a href="./sentinel-hub-custom-script.html">Sentinel Hub Custom Script</a>
        &mdash; calling <code>source.setEvalscript()</code> to update the Evalscript used in rendering tiles.
      </li>
    </ul>
  </p>

tags: "Sentinel Hub, process"
---
<div id="map" class="map"></div>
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

source.on('change', () => {
  if (source.getState() === 'error') {
    alert(source.getError());
  }
});
```
