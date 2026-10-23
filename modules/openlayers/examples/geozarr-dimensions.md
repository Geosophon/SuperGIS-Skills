# geozarr-dimensions

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/geozarr-dimensions.html`

## 页面

```html
---
layout: example.html
title: GeoZarr dimensions
shortdesc: Stepping through the time dimension of a GeoZarr cube with a slider.
docs: >

  A GeoZarr array can have non-spatial dimensions such as `time`. This example steps through the
  `time` axis of a Sentinel-1 radar cube with a slider: `getDimensions()` reports the axis with its
  size and units, `updateDimensions()` reloads the chosen slice in place, and `getValue` reads the
  axis value to label it with the acquisition date.


  The cube images the 2021 Cumbre Vieja eruption on La Palma as a dual-polarization composite: the
  VV and VH bands (vertical transmit, vertical vs. horizontal receive) map to red and green, and
  their ratio to blue.

tags: "zarr, geozarr, sentinel-1, time, dimensions"
experimental: true
---
<div id="map" class="map"></div>
<div class="row mt-2 g-2 align-items-center">
  <div class="col-auto">
    <label class="col-form-label" for="time">Time</label>
  </div>
  <div class="col-auto">
    <input type="range" class="form-range align-middle" id="time" min="0" max="0" value="0" step="1" style="width: 220px;" disabled>
  </div>
  <div class="col-auto">
    <span id="time-label" class="text-body-secondary">loading…</span>
  </div>
</div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import {
  getView,
  withExtentCenter,
  withHigherResolutions,
  withLowerResolutions,
  withZoom,
} from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import GeoZarr from '../src/ol/source/GeoZarr.js';
import OSM from '../src/ol/source/OSM.js';

// Point the url straight at the cube's `descending` orbit group, which keeps
// this a plain single-group source whose only non-spatial dimension is time.
const url =
  'https://s3.explorer.eopf.copernicus.eu/esa-zarr-sentinel-explorer-fra/tests-output/sentinel-1-grd-rtc-staging/s1-rtc-28RBS.zarr/descending';
const source = new GeoZarr({url, bands: ['vv', 'vh']});

// Dual-polarization composite from two geo-bands: VV -> red, VH -> green, and
// their ratio VV/VH -> blue. Radar backscatter is a small float, so each
// channel is rescaled from a fixed [low, high] range to the 0-255 display range.
const style = {
  color: [
    'color',
    ['interpolate', ['linear'], ['band', 1], 0, 0, 0.4, 255], // VV
    ['interpolate', ['linear'], ['band', 2], 0, 0, 0.1, 255], // VH
    ['interpolate', ['linear'], ['/', ['band', 1], ['band', 2]], 1, 0, 15, 255], // VV/VH
  ],
};

const map = new Map({
  target: 'map',
  layers: [new TileLayer({source: new OSM()}), new TileLayer({style, source})],
  view: getView(
    source,
    withLowerResolutions(1),
    withHigherResolutions(2),
    withExtentCenter(),
    withZoom(2),
  ),
});

const slider = document.getElementById('time');
const label = document.getElementById('time-label');

source
  .getDimensions()
  .then(async ({time}) => {
    const {units} = time.attributes;
    // units is something like "nanoseconds since 1970-01-01",
    const epoch = Date.parse(units.split(' since ')[1]);
    const toDate = (value) => new Date(epoch + Number(value) / 1e6);

    const slices = await Promise.all(
      [...Array(time.size).keys()].map(async (index) => ({
        index,
        date: toDate(await source.getValue('time', index)),
      })),
    );
    // The cube stores its time slices out of chronological order, so sort them.
    slices.sort((a, b) => a.date - b.date);

    function showSlice(position) {
      const {index, date} = slices[position];
      source.updateDimensions({time: index});
      label.textContent = date.toISOString().slice(0, 16).replace('T', ' ');
    }

    slider.max = String(time.size - 1);
    slider.disabled = false;
    slider.addEventListener('input', () => showSlice(Number(slider.value)));
    showSlice(0);
  })
  .catch(() => (label.textContent = 'Failed to load the GeoZarr store.'));
```
