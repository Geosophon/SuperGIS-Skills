# layer-group

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/layer-group.html`

## 页面

```html
---
layout: example.html
title: Layer Groups
shortdesc: Example of a map with layer group.
docs: >
  Example of a map with layer group.
tags: "tilejson, input, bind, group, layergroup"
---
<div id="map" class="map"></div>
<div id="layertree">
  <h5>Click on layer nodes below to change their properties.</h5>
  <ul>
    <li><span>OSM layer</span>
      <fieldset id="layer0">
        <label class="checkbox" for="visible0">
          visible <input id="visible0" class="visible" type="checkbox"/>
        </label>
        <label>
          opacity <input class="opacity" type="range" min="0" max="1" step="0.01"/>
        </label>
      </fieldset>
    </li>
    <li>
      <span>Layer group</span>
      <fieldset id="layer1">
        <label class="checkbox" for="visible1">
          visible <input id="visible1" class="visible" type="checkbox"/>
        </label>
        <label>
          opacity <input class="opacity" type="range" min="0" max="1" step="0.01"/>
        </label>
      </fieldset>
      <ul>
        <li>
          <span>Food insecurity layer</span>
          <fieldset id="layer10">
            <label class="checkbox" for="visible10">
              visible <input id="visible10" class="visible" type="checkbox"/>
            </label>
            <label>
              opacity <input class="opacity" type="range" min="0" max="1" step="0.01"/>
            </label>
          </fieldset>
        </li>
        <li>
          <span>World borders layer</span>
          <fieldset id="layer11">
            <label class="checkbox" for="visible11">
              visible <input id="visible11" class="visible" type="checkbox"/>
            </label>
            <label>
              opacity <input class="opacity" type="range" min="0" max="1" step="0.01"/>
            </label>
          </fieldset>
        </li>
      </ul>
    </li>
  </ul>
</div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import LayerGroup from '../src/ol/layer/Group.js';
import TileLayer from '../src/ol/layer/Tile.js';
import {fromLonLat} from '../src/ol/proj.js';
import OSM from '../src/ol/source/OSM.js';
import TileJSON from '../src/ol/source/TileJSON.js';

const key =
  'YOUR_TOKEN';

const map = new Map({
  layers: [
    new TileLayer({
      source: new OSM(),
    }),
    new LayerGroup({
      layers: [
        new TileLayer({
          source: new TileJSON({
            url:
              'https://api.tiles.mapbox.com/v4/mapbox.20110804-hoa-foodinsecurity-3month.json?secure&access_token=' +
              key,
            crossOrigin: 'anonymous',
          }),
        }),
        new TileLayer({
          source: new TileJSON({
            url:
              'https://api.tiles.mapbox.com/v4/mapbox.world-borders-light.json?secure&access_token=' +
              key,
            crossOrigin: 'anonymous',
          }),
        }),
      ],
    }),
  ],
  target: 'map',
  view: new View({
    center: fromLonLat([37.4057, 8.81566]),
    zoom: 4,
  }),
});

function bindInputs(layerid, layer) {
  const visibilityInput = document.querySelector(layerid + ' input.visible');
  visibilityInput.addEventListener('change', function () {
    layer.setVisible(this.checked);
  });
  visibilityInput.addEventListener('change', function () {
    layer.setVisible(this.checked);
  });
  visibilityInput.checked = layer.getVisible();

  const opacityInput = document.querySelector(layerid + ' input.opacity');
  opacityInput.addEventListener('input', function () {
    layer.setOpacity(parseFloat(this.value));
  });
  opacityInput.value = String(layer.getOpacity());
}
function setup(id, group) {
  group.getLayers().forEach(function (layer, i) {
    const layerid = id + i;
    bindInputs(layerid, layer);
    if (layer instanceof LayerGroup) {
      setup(layerid, layer);
    }
  });
}
setup('#layer', map.getLayerGroup());

document.querySelectorAll('#layertree li > span').forEach(function (element) {
  element.addEventListener('click', function () {
    this.parentNode.querySelector('fieldset').style.display =
      this.parentNode.querySelector('fieldset').style.display === 'none'
        ? ''
        : 'none';
  });
  element.parentNode.querySelector('fieldset').style.display = 'none';
});
```
