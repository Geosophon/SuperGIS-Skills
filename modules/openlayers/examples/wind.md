# wind

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/wind.html`

## 页面

```html
---
layout: example-verbatim.html
title: Wind
shortdesc: Rendering wind velocities with a flow layer.
docs: >
  This example uses a flow layer to render wind velocity.  The input wind velocity data is encoded
  in a PNG, and much of the example code is related to sampling that PNG and generating data tiles
  representing a velocity field.  The first band (or the red channel) of the data tile is the east-west
  component vector of the wind velocity, and the second band (or green channel) is the north-south
  component vector.  The flow layer is configured with this data tile source and a style for applying
  a color ramp based on wind speed.
experimental: true
tags: "wind"
---
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title>Wind</title>
    <link rel="stylesheet" type="text/css" href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" crossorigin="anonymous">
    <link rel="stylesheet" type="text/css" href="/theme/ol.css">
    <link rel="stylesheet" type="text/css" href="/theme/site.css">
    <style>
      html, body {
        margin: 0;
        padding: 0;
        width: 100%;
        height: 100%;
      }
      #map {
        width: 100%;
        height: 100%;
        background-color: #a8a8a8;
      }
    </style>
  </head>
  <body>
    <div id="map"></div>
    <div id="experimental-notice" class="alert alert-warning alert-dismissible" role="alert" style="position: absolute; bottom: 0; margin: 1em;">
      <button id="experimental-dismiss" type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
      This example uses features that are not part of the stable API and subject to change between releases.  Consult the <a href="/en/latest/apidoc/">API documentation</a>
      to see what is supported in the latest release.
    </div>

    <script type="module" src="wind.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

## 脚本

```js
import colormap from 'colormap';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import GeoJSON from '../src/ol/format/GeoJSON.js';
import {DEVICE_PIXEL_RATIO} from '../src/ol/has.js';
import Flow from '../src/ol/layer/Flow.js';
import WebGLVectorLayer from '../src/ol/layer/WebGLVector.js';
import {get as getProjection, transform} from '../src/ol/proj.js';
import DataTileSource from '../src/ol/source/DataTile.js';
import VectorSource from '../src/ol/source/Vector.js';
import {createXYZ, wrapX} from '../src/ol/tilegrid.js';

const windData = new Promise((resolve, reject) => {
  const image = new Image();
  image.onload = () => {
    const canvas = document.createElement('canvas');
    const width = image.width;
    const height = image.height;
    canvas.width = width;
    canvas.height = height;

    const context = canvas.getContext('2d');
    context.drawImage(image, 0, 0);
    const data = context.getImageData(0, 0, width, height).data;
    resolve({data, width, height});
  };
  image.onerror = () => {
    reject(new Error('failed to load'));
  };
  image.src = './data/wind.png';
});

function bilinearInterpolation(xAlong, yAlong, v11, v21, v12, v22) {
  const q11 = (1 - xAlong) * (1 - yAlong) * v11;
  const q21 = xAlong * (1 - yAlong) * v21;
  const q12 = (1 - xAlong) * yAlong * v12;
  const q22 = xAlong * yAlong * v22;
  return q11 + q21 + q12 + q22;
}

function interpolatePixels(xAlong, yAlong, p11, p21, p12, p22) {
  return p11.map((_, i) =>
    bilinearInterpolation(xAlong, yAlong, p11[i], p21[i], p12[i], p22[i]),
  );
}

const dataTileGrid = createXYZ();
const dataTileSize = 256;

const inputImageProjection = getProjection('EPSG:4326');
const dataTileProjection = getProjection('EPSG:3857');

const inputBands = 4;
const dataBands = 3;

// range of wind velocities
// these values are stretched between 0 and 255 in the png
const minU = -21.32;
const maxU = 26.8;
const deltaU = maxU - minU;
const minV = -21.57;
const maxV = 21.42;
const deltaV = maxV - minV;

const wind = new DataTileSource({
  // transition must be 0, see https://github.com/openlayers/openlayers/issues/16119
  transition: 0,
  wrapX: true,
  async loader(z, x, y) {
    const {
      data: inputData,
      width: inputWidth,
      height: inputHeight,
    } = await windData;

    const tileCoord = wrapX(dataTileGrid, [z, x, y], dataTileProjection);
    const extent = dataTileGrid.getTileCoordExtent(tileCoord);
    const resolution = dataTileGrid.getResolution(z);
    const data = new Float32Array(dataTileSize * dataTileSize * dataBands);
    for (let row = 0; row < dataTileSize; ++row) {
      let offset = row * dataTileSize * dataBands;
      const mapY = extent[3] - row * resolution;
      for (let col = 0; col < dataTileSize; ++col) {
        const mapX = extent[0] + col * resolution;
        const [lon, lat] = transform(
          [mapX, mapY],
          dataTileProjection,
          inputImageProjection,
        );

        const x = (inputWidth * (lon + 180)) / 360;
        let x1 = Math.floor(x);
        let x2 = Math.ceil(x);
        const xAlong = x - x1;
        if (x1 < 0) {
          x1 += inputWidth;
        }
        if (x2 >= inputWidth) {
          x2 -= inputWidth;
        }

        const y = (inputHeight * (90 - lat)) / 180;
        let y1 = Math.floor(y);
        let y2 = Math.ceil(y);
        const yAlong = y - y1;
        if (y1 < 0) {
          y1 = 0;
        }
        if (y2 >= inputHeight) {
          y2 = inputHeight - 1;
        }

        const corners = [
          [x1, y1],
          [x2, y1],
          [x1, y2],
          [x2, y2],
        ];

        const pixels = corners.map(([cx, cy]) => {
          const inputOffset = (cy * 360 + cx) * inputBands;
          return [inputData[inputOffset], inputData[inputOffset + 1]];
        });

        const interpolated = interpolatePixels(xAlong, yAlong, ...pixels);
        const u = minU + (deltaU * interpolated[0]) / 255;
        const v = minV + (deltaV * interpolated[1]) / 255;

        data[offset] = u;
        data[offset + 1] = v;
        offset += dataBands;
      }
    }
    return data;
  },
});

const maxSpeed = 20;
const colors = colormap({
  colormap: 'viridis',
  nshades: 10,
  alpha: 0.75,
  format: 'rgba',
});
const colorStops = [];
for (let i = 0; i < colors.length; ++i) {
  colorStops.push((i * maxSpeed) / (colors.length - 1));
  colorStops.push(colors[i]);
}

const map = new Map({
  target: 'map',
  pixelRatio: Math.min(DEVICE_PIXEL_RATIO, 2),
  layers: [
    new WebGLVectorLayer({
      source: new VectorSource({
        url: 'https://openlayers.org/data/vector/ocean.json',
        format: new GeoJSON(),
      }),
      style: {
        'fill-color': '#555555',
      },
    }),
    new Flow({
      source: wind,
      maxSpeed,
      style: {
        color: ['interpolate', ['linear'], ['get', 'speed'], ...colorStops],
      },
    }),
  ],
  view: new View({
    center: [0, 0],
    zoom: 0,
  }),
});
```
