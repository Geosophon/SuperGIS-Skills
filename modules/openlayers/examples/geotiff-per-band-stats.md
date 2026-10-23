# geotiff-per-band-stats

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/geotiff-per-band-stats.html`

## 页面

```html
---
layout: example.html
title: GeoTIFF per band statistics
shortdesc: Demonstrates how a GeoTIFF can be rendered with different min and max values for each band.
docs: >
  <p>
    This example demonstrates how a GeoTIFF can be rendered with different min and max values for each band to improve visualization of the data without using styles. The <code>GeoTIFF</code> source supports an array of values for <code>min</code>, <code>max</code> and <code>nodata</code>, so each band can be configured independently.
  </p>

tags: "geotiff, statistics, visualization"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import GeoTIFF from '../src/ol/source/GeoTIFF.js';

const source = new GeoTIFF({
  sources: [
    {
      url: 'https://spacenet-dataset.s3.amazonaws.com/spacenet/SN3_roads/train/AOI_3_Paris/PS-RGB/SN3_roads_train_AOI_3_Paris_PS-RGB_img101.tif',
      nodata: 0,
      min: [110, 216, 217],
      max: [586, 579, 432],
    },
  ],
});

const map = new Map({
  target: 'map',
  layers: [new TileLayer({source})],
  view: source.getView(),
});
```
