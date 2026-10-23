# cog-custom-client

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/cog-custom-client.html`

## 页面

```html
---
layout: example.html
title: Cloud Optimized GeoTIFF (COG) with Custom Loader
shortdesc: Rendering a COG with a custom loader function.
docs: >
  Tiled data from a Cloud Optimized GeoTIFF (COG) can be rendered as a layer.  In this
  example, a custom loader function is provided to handle requests with custom headers
  or authentication logic. The loader receives the URL, headers, and an abort signal,
  and must return a Response object.
tags: "cog"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import {
  getView,
  withExtentCenter,
  withHigherResolutions,
} from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import GeoTIFF from '../src/ol/source/GeoTIFF.js';

const dataUrl =
  'https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/36/Q/WD/2020/7/S2A_36QWD_20200701_0_L2A/TCI.tif';

const source = new GeoTIFF({
  sources: [
    {
      url: dataUrl,
      // Use a custom loader function to control how the data is fetched.
      // The function receives the URL, request headers, and an abort signal.
      loader: (url, headers, abortSignal) => {
        // Add custom headers (e.g., authentication tokens)
        const customHeaders = {
          ...headers,
          // Example: 'Authorization': 'Bearer your-token-here',
        };

        // Optionally add custom logic (logging, retry logic, caching, etc.)

        return fetch(url, {
          headers: customHeaders,
          signal: abortSignal,
        });
      },
    },
  ],
});

const map = new Map({
  target: 'map',
  layers: [
    new TileLayer({
      source: source,
    }),
  ],
  view: getView(source, withHigherResolutions(1), withExtentCenter()),
});
```
