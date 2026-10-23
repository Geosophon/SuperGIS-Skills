# cog-math-raster

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/cog-math-raster.html`

## 页面

```html
---
layout: example.html
title: NDVI from a COG with a raster source
shortdesc: Running a pixel operation over multi-band data tiles.
docs: >
  This example computes the Normalized Difference Vegetation Index (NDVI) from two Sentinel 2 bands
  using an <code>ol/source/Raster</code> operation.  The raster source takes a <code>GeoTIFF</code> data
  tile source as input, samples it at its native tile resolution, and runs a pixel operation that maps
  NDVI to a color ramp.  The map view is in Web Mercator, so the operation runs in the source's own
  projection and its result is reprojected to the view - the OSM base layer shows the alignment.
  Compare with the <a href="../cog-math.html">NDVI from a Sentinel 2 COG</a> example, which uses a WebGL
  layer style instead.  Move the pointer over the map to read the NDVI value from the source's
  <code>getData()</code> lookup.
tags: "cog, ndvi, raster"
---
<div id="map" class="map"></div>
<div>NDVI at pointer: <span id="output">&nbsp;</span></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import ImageLayer from '../src/ol/layer/Image.js';
import GeoTIFF from '../src/ol/source/GeoTIFF.js';
import RasterSource from '../src/ol/source/Raster.js';

// `normalize: false` keeps the raw 16-bit reflectance as Float32Array data, so
// the operation runs the NDVI math on the actual band values.
const cog = new GeoTIFF({
  normalize: false,
  sources: [
    {
      // visible red
      url: 'https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/36/Q/WD/2020/7/S2A_36QWD_20200701_0_L2A/B04.tif',
    },
    {
      // near infrared
      url: 'https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/36/Q/WD/2020/7/S2A_36QWD_20200701_0_L2A/B08.tif',
    },
  ],
});

// NDVI color ramp, handed to the operation in "beforeoperations".
const ndviStops = [
  -0.2,
  [191, 191, 191],
  -0.1,
  [219, 219, 219],
  0,
  [255, 255, 224],
  0.025,
  [255, 250, 204],
  0.05,
  [237, 232, 181],
  0.075,
  [222, 217, 156],
  0.1,
  [204, 199, 130],
  0.125,
  [189, 184, 107],
  0.15,
  [176, 194, 97],
  0.175,
  [163, 204, 89],
  0.2,
  [145, 191, 82],
  0.25,
  [128, 179, 71],
  0.3,
  [112, 163, 64],
  0.35,
  [97, 150, 54],
  0.4,
  [79, 138, 46],
  0.45,
  [64, 125, 36],
  0.5,
  [48, 110, 28],
  0.55,
  [33, 97, 18],
  0.6,
  [15, 84, 10],
  0.65,
  [0, 69, 0],
];

/**
 * Map a value to an `[r, g, b, a]` color using a ramp of `value, [r, g, b]`
 * stops.  Provided to the operation with the `lib` option so it is available in
 * the worker.
 * @param {number} value The value to map.
 * @param {Array<number|Array<number>>} stops Flat `value, color` ramp stops.
 * @return {Array<number>} The `[r, g, b, a]` color.
 */
function colorFromRamp(value, stops) {
  if (value <= stops[0]) {
    const first = stops[1];
    return [first[0], first[1], first[2], 255];
  }
  for (let i = 2; i < stops.length; i += 2) {
    if (value <= stops[i]) {
      const lowValue = stops[i - 2];
      const lowColor = stops[i - 1];
      const highValue = stops[i];
      const highColor = stops[i + 1];
      const f = (value - lowValue) / (highValue - lowValue);
      return [
        lowColor[0] + f * (highColor[0] - lowColor[0]),
        lowColor[1] + f * (highColor[1] - lowColor[1]),
        lowColor[2] + f * (highColor[2] - lowColor[2]),
        255,
      ];
    }
  }
  const last = stops[stops.length - 1];
  return [last[0], last[1], last[2], 255];
}

/**
 * Compute NDVI from the two input bands and map it through the color ramp.
 * @param {Array<Array<number>>} pixels One pixel per input source; the first
 *     (and only) input carries the red and near-infrared bands.
 * @param {Object} data The object populated in the "beforeoperations" event.
 * @return {Array<number>} An `[r, g, b, a]` pixel.
 */
function ndviToColor(pixels, data) {
  const red = pixels[0][0];
  const nir = pixels[0][1];
  const sum = nir + red;
  if (!sum) {
    // transparent outside the data
    return [0, 0, 0, 0];
  }
  return colorFromRamp((nir - red) / sum, data.stops);
}

const raster = new RasterSource({
  sources: [cog],
  operation: ndviToColor,
  // Functions in the `lib` object are available to the operation in the worker.
  lib: {
    colorFromRamp: colorFromRamp,
  },
});

raster.on('beforeoperations', (event) => {
  event.data.stops = ndviStops;
});

const map = new Map({
  target: 'map',
  layers: [new ImageLayer({source: raster})],
  view: cog.getView(),
});

// getData() returns the input band values at a coordinate, so we can compute
// and show the NDVI value the color above was derived from.
const output = document.getElementById('output');
map.on(['pointermove', 'click'], function (event) {
  const pixels = raster.getData(event.coordinate);
  if (!pixels) {
    output.textContent = ' ';
    return;
  }
  const [red, nir] = pixels[0];
  const sum = nir + red;
  output.textContent = sum ? ((nir - red) / sum).toFixed(2) : ' ';
});
```
