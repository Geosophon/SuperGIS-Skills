# azure-maps

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/azure-maps.html`

## 页面

```html
---
layout: example.html
title: Azure Maps
shortdesc: Example of a Azure Maps layer.
docs: >
  This example renders a tile layer with a source that uses the Azure maps API (former Bing).
  The Processing API requires a key. The form above can be used to provide YOUR primary key.
  You can follow this documentation to get your own Azure Maps key:
  <a href="https://learn.microsoft.com/en-us/azure/azure-maps/quick-demo-map-app" target="_blank">https://learn.microsoft.com/en-us/azure/azure-maps/quick-demo-map-app</a>
tags: "azure, azure-maps, bing-maps"
---

  <div id="auth-interface">
    <form id="auth-form">
      <input type="text" id="secret" placeholder="Your Azure Maps primary key" required>
      <button type="submit">Ok show the map</button>
    </form>
  </div>

  <div id="map-container">
    <div id="map"></div>
    <div class="layer-switcher">
      <button class="layer-btn active" value="0">Satellite</button>
      <button class="layer-btn" value="1">Roads</button>
      <button class="layer-btn" value="2">Dark</button>
    </div>
  </div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/Tile.js';
import {useGeographic} from '../src/ol/proj.js';
import ImageTile from '../src/ol/source/ImageTile.js';

useGeographic();

const someTilesetId = [
  'microsoft.imagery',
  'microsoft.base.road',
  'microsoft.base.darkgrey',
];

const baseUrl =
  'https://atlas.microsoft.com/map/tile?zoom={z}&x={x}&y={y}&tileSize=256&language=EN&&api-version=2.0';

let subscriptionKey, currentLayer, map;

document.getElementById('auth-form').addEventListener('submit', (event) => {
  event.preventDefault();
  subscriptionKey = document.getElementById('secret').value.trim();

  map = new Map({
    target: 'map',
    view: new View({
      center: [2.35, 48.85],
      zoom: 12,
    }),
  });
  document.getElementById('auth-interface').style.display = 'none';
  document.getElementById('map-container').style.display = 'block';

  // Add behavior to the tileset buttons
  document.querySelectorAll('.layer-btn').forEach((btn) => {
    btn.addEventListener('click', () => {
      updateLayer(Number(btn.value));
    });
  });

  updateLayer(0);
});

function updateLayer(index) {
  currentLayer = new TileLayer({
    source: new ImageTile({
      url: `${baseUrl}&subscription-key=${subscriptionKey}&tilesetId=${someTilesetId[index]}`,
      crossOrigin: 'anonymous',
      attributions: `© ${new Date().getFullYear()} TomTom, Microsoft`,
    }),
  });

  map.addLayer(currentLayer);

  // Remove previous layers after the map has rendered
  map.once('rendercomplete', () => {
    for (const layer of map.getLayers().getArray()) {
      if (layer === currentLayer) {
        break; // Skip the newly added layer
      }
      map.removeLayer(layer);
    }
  });

  // Update state of the tileset buttons
  document.querySelectorAll('.layer-btn').forEach((btn) => {
    btn.classList.toggle('active', btn.value == index);
  });
}
```
