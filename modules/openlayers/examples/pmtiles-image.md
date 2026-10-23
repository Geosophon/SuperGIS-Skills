# pmtiles-image

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/pmtiles-image.html`

## 页面

```html
---
layout: example.html
title: PMTiles Image Tiles
shortdesc: Displaying image tiles from a PMTiles archive.
docs: >
  This example shows image tiles from a [PMTiles](https://github.com/protomaps/PMTiles) source.
  A PMTiles archive can contain tiled data in a variety of formats. In this example, the PMTiles
  archive contains image-encoded tiles. The [PMTiles JavaScript API](https://pmtiles.io/typedoc/)
  is used to issue range requests for tile data given tile z, x, y coordinates. The `ImageTile`
  source is configured with a `loader` that returns a promise for a loaded image. The loader
  in this example converts the PMTiles response data into a [data URL](https://developer.mozilla.org/en-US/docs/Web/URI/Schemes/data)
  and then uses the browser's built-in image decoder to turn the data URL into an image.

tags: "pmtiles, raster, image tiles"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import {PMTiles} from 'pmtiles';
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import Layer from '../src/ol/layer/WebGLTile.js';
import {useGeographic} from '../src/ol/proj.js';
import Source from '../src/ol/source/ImageTile.js';

useGeographic();

const tiles = new PMTiles(
  'https://pmtiles.io/stamen_toner(raster)CC-BY+ODbL_z3.pmtiles',
);

/**
 * @param {string} src The image source URL.
 * @return {Promise<HTMLImageElement>} Resolves with the loaded image.
 */
function loadImage(src) {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.addEventListener('load', () => resolve(img));
    img.addEventListener('error', () => reject(new Error('load failed')));
    img.src = src;
  });
}

const source = new Source({
  async loader(z, x, y, {signal}) {
    const response = await tiles.getZxy(z, x, y, signal);
    const blob = new Blob([response.data]);
    const src = URL.createObjectURL(blob);
    const image = await loadImage(src);
    URL.revokeObjectURL(src);
    return image;
  },
  attributions:
    'Map tiles by <a href="http://stamen.com">Stamen Design</a>, under <a href="http://creativecommons.org/licenses/by/4.0">CC BY 4.0</a>. Data by <a href="http://openstreetmap.org">OpenStreetMap</a>, under <a href="http://www.openstreetmap.org/copyright">ODbL</a>.',
});

const map = new Map({
  layers: [new Layer({source})],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
    maxZoom: 4,
  }),
});
```
