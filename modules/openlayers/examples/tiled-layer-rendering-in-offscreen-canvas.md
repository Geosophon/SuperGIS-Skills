# tiled-layer-rendering-in-offscreen-canvas

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/tiled-layer-rendering-in-offscreen-canvas.html`

## 页面

```html
---
layout: example.html
title: Tiled Layer Rendering in an Offscreen Canvas
shortdesc: Simplified example of a tiled layer strategy using a map that lives inside a worker.
docs: >
  The tiles of the map in this example are rendered in a web worker, using `OffscreenCanvas`. This can be improved by using a pool of workers to enable parallel, multi-threaded rendering.
tags: "worker, offscreencanvas, tiles"
sources:
  - path: tiled-layer-rendering-in-offscreen-canvas.worker.js
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/Tile.js';
import ImageTileSource from '../src/ol/source/ImageTile.js';
const worker = new Worker(
  new URL(
    './tiled-layer-rendering-in-offscreen-canvas.worker.js',
    import.meta.url,
  ),
  {type: 'module'},
);

const tileQueue = [];

new Map({
  layers: [
    new TileLayer({
      source: new ImageTileSource({
        tileSize: 512,
        loader: (z, x, y) => {
          return new Promise((resolve) => {
            const loadTile = () => {
              const handleMessage = ({data: {action, imageData}}) => {
                if (action !== 'rendered') {
                  return;
                }
                worker.removeEventListener('message', handleMessage);
                resolve(imageData);
                tileQueue.shift();
                const loadNextTile = tileQueue[0];
                loadNextTile?.();
              };
              worker.addEventListener('message', handleMessage);
              worker.postMessage({action: 'render', tile: [z, x, y]});
            };
            if (tileQueue.length === 0) {
              loadTile();
            }
            tileQueue.push(loadTile);
          });
        },
        attributions: [
          '<a href="https://www.openstreetmap.org/copyright" target="_blank">© OpenStreetMap contributors</a>',
        ],
      }),
    }),
  ],
  target: 'map',
  view: new View({
    center: [0, 0],
    zoom: 2,
  }),
});
```
