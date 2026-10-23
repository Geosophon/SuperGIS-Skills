# geotiff-reprojection

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/openlayers/examples/geotiff-reprojection.html`

## 页面

```html
---
layout: example.html
title: GeoTIFF Reprojection
shortdesc: Demonstrates how a GeoTIFF can be rendered in a different projection.
docs: >
  <p>
    This example demonstrates how data from a GeoTIFF in one projection can be displayed on a map with a
    different projection. For other source types, it is necessary to specify the source projection when
    it differs from the map view projection. In this example, information about the source projection is
    included in the GeoTIFF metadata, so it doesn't need to be specified in the application code.
  </p>
  <p>
    The <code>source.getView()</code> method returns a promise that resolves after the GeoTIFF metadata has
    been fetched. This can be used to get the image projection information along with the image extent and
    center coordinates. The <code>transform()</code> function is used to transform the source imagery center
    coordinate when updating the view.
  </p>
  <p>
    OpenLayers has built-in reprojection support for sources in Universal Transverse Mercator (UTM)
    projections. Since the source data shown here is in UTM Zone 36 N, no additional configuration is needed
    to reproject the data to the map projection (Spherical Mercator).
  </p>
  <p>
    See these other examples for details on the following:
    <ul>
      <li>
        <a href="./reprojection.html">Reprojection with Proj4js</a>
        &mdash; using the Proj4js library to reproject raster sources between a variety of projections.
      </li>
      <li>
        <a href="./cog-projection.html">Projection Lookup</a>
        &mdash; using an external service to look up projection configuration information.
      </li>
    </ul>
  </p>

tags: "cog, geotiff, reprojection, utm"
---
<div id="map" class="map"></div>
```

## 脚本

```js
import Map from '../src/ol/Map.js';
import View from '../src/ol/View.js';
import TileLayer from '../src/ol/layer/WebGLTile.js';
import {transform} from '../src/ol/proj.js';
import GeoTIFF from '../src/ol/source/GeoTIFF.js';

const source = new GeoTIFF({
  sources: [
    {
      url: 'https://sentinel-cogs.s3.us-west-2.amazonaws.com/sentinel-s2-l2a-cogs/36/Q/WD/2020/7/S2A_36QWD_20200701_0_L2A/TCI.tif',
    },
  ],
});

const map = new Map({
  target: 'map',
  layers: [new TileLayer({source})],
  view: new View({
    center: [0, 0],
    zoom: 12,
  }),
});

// after GeoTIFF metadata has been read, recenter the map to show the image
source.getView().then((sourceView) => {
  const view = map.getView();

  // transform the image center to view coorindates
  const center = transform(
    sourceView.center,
    sourceView.projection,
    view.getProjection(),
  );

  // update the view to show the image
  view.setCenter(center);
});
```
