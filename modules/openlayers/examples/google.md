# google

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/google.html`

## 页面

```html
---
layout: example.html
title: Google Maps
shortdesc: Map with tiles from Google Maps
docs: >
  This example demonstrates how to display tiles from Google's Map Tiles API in a map.  To use the Google Map Tiles API,
  you need to set up a Google Cloud project and create an API key for your application.  See the
  [Map Tiles API documentation](https://developers.google.com/maps/documentation/tile/overview) for instructions.<br>
  The `ol/source/Google` source can be used with a tile layer and is configured by passing properties to the constructor
  that are used in creating the [session token request](https://developers.google.com/maps/documentation/tile/session_tokens)
  for accessing the tiles.  The `mapType` defaults to `'roadmap'` and can be changed to any of the [supported map types](https://developers.google.com/maps/documentation/tile/session_tokens#required_fields).<br> 
  When using the Google source, please make sure you comply with the Google [Map Tiles API Policies](https://developers.google.com/maps/documentation/tile/policies), by adding the [Google logo](https://developers.google.com/maps/documentation/tile/policies#logo) in the bottom-left corner of the map. You can add the logo as a static image by using a custom OpenLayers control, as shown in the example below.
tags: "google"
---
<div id="map" class="map">
  <dialog open>
    <form method="dialog" id="key-form">
      <label>Your API key
        <input type="password" name="key">
      </label>
      <button type="submit">show map</button>
    </form>
  </dialog>
</div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Control from '../src/ol/control/Control.js';
import {defaults as defaultControls} from '../src/ol/control/defaults.js';
import Layer from '../src/ol/layer/WebGLTile.js';
import Google from '../src/ol/source/Google.js';

function showMap(key) {
  const source = new Google({
    key,
    scale: 'scaleFactor2x',
    highDpi: true,
  });

  source.on('change', () => {
    if (source.getState() === 'error') {
      alert(source.getError());
    }
  });

  class GoogleLogoControl extends Control {
    constructor() {
      const element = document.createElement('img');
      element.style.pointerEvents = 'none';
      element.style.position = 'absolute';
      element.style.bottom = '5px';
      element.style.left = '5px';
      element.src =
        'https://developers.google.com/static/maps/documentation/images/google_on_white.png';
      super({
        element: element,
      });
    }
  }

  const map = new Map({
    layers: [new Layer({source})],
    controls: defaultControls().extend([new GoogleLogoControl()]),
    target: 'map',
    view: new View({
      center: [0, 0],
      zoom: 2,
    }),
  });
}

document.getElementById('key-form').addEventListener('submit', (event) => {
  showMap(event.target.elements['key'].value);
});
```
