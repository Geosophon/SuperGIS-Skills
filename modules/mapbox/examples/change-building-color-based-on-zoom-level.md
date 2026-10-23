# Change building color based on zoom level

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/change-building-color-based-on-zoom-level.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Change building color based on zoom level

This example creates a customized map experience by changing the colors and opacity of buildings as the map is zoomed in.

It uses the [`setPaintProperty()`](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#setpaintproperty) method with the [`interpolate` expression](https://docs.mapbox.com/style-spec/reference/expressions/#interpolate) to gradually change the [`fill-color`](https://docs.mapbox.com/style-spec/reference/layers/#paint-fill-fill-color) of the `building` layer from beige to yellow and increase the [`fill-opacity`](https://docs.mapbox.com/style-spec/reference/layers/#paint-fill-fill-opacity) as the zoom level increases. This example ties the zoom behavior to a button click, but your implementation could use a different trigger.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Change building color based on zoom level</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<style>
    #zoom {
        display: block;
        position: relative;
        margin: 20px auto;
        width: 50%;
        height: 40px;
        padding: 10px;
        border: none;
        border-radius: 3px;
        font-size: 12px;
        text-align: center;
        color: #fff;
        background: #ee8a65;
    }
</style>
<div id="map"></div>
<button id="zoom">Zoom to buildings</button>
<script>
    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map', // container ID
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/streets-v12', // style URL
        center: [-90.73414, 14.55524], // starting position [lng, lat]
        zoom: 15 // starting zoom
    });

    map.on('load', () => {
        map.setPaintProperty('building', 'fill-color', [
            'interpolate',
            // Set the exponential rate of change to 0.5
            ['exponential', 0.5],
            ['zoom'],
            // When zoom is 15, buildings will be beige.
            15,
            '#D9D3C9',
            // When zoom is 18 or higher, buildings will be yellow.
            18,
            '#ffd700'
        ]);

        map.setPaintProperty('building', 'fill-opacity', [
            'interpolate',
            // Set the exponential rate of change to 0.5
            ['exponential', 0.5],
            ['zoom'],
            // When zoom is 10, buildings will be 100% transparent.
            10,
            0.5,
            // When zoom is 18 or higher, buildings will be 100% opaque.
            18,
            1
        ]);
    });

    // When the button is clicked, zoom in to zoom level 19.
    // The animation duration is 9000 milliseconds.
    document.getElementById('zoom').addEventListener('click', () => {
        map.zoomTo(18, { duration: 9000 });
    });
</script>

</body>
</html>
```

**React**

```jsx
import React, { useEffect, useRef } from 'react';
import * as mapboxgl from 'mapbox-gl/esm';
import 'mapbox-gl/dist/mapbox-gl.css';

const MapboxExample = () => {
  const mapContainerRef = useRef();
  const mapRef = useRef();

  useEffect(() => {
    mapRef.current = new mapboxgl.Map({
      // TO MAKE THE MAP APPEAR YOU MUST
      // ADD YOUR ACCESS TOKEN FROM
      // https://account.mapbox.com
      accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
      container: 'map', // container ID
      // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
      style: 'mapbox://styles/mapbox/streets-v12', // style URL
      center: [-90.73414, 14.55524], // starting position [lng, lat]
      zoom: 15 // starting zoom
    });

    mapRef.current.on('load', () => {
      mapRef.current.setPaintProperty('building', 'fill-color', [
        'interpolate',
        // Set the exponential rate of change to 0.5
        ['exponential', 0.5],
        ['zoom'],
        // When zoom is 15, buildings will be beige.
        15,
        '#D9D3C9',
        // When zoom is 18 or higher, buildings will be yellow.
        18,
        '#ffd700'
      ]);

      mapRef.current.setPaintProperty('building', 'fill-opacity', [
        'interpolate',
        // Set the exponential rate of change to 0.5
        ['exponential', 0.5],
        ['zoom'],
        // When zoom is 10, buildings will be 100% transparent.
        10,
        0.5,
        // When zoom is 18 or higher, buildings will be 100% opaque.
        18,
        1
      ]);
    });

    // When the button is clicked, zoom in to zoom level 19.
    // The animation duration is 9000 milliseconds.
    document.getElementById('zoom').addEventListener('click', () => {
      mapRef.current.zoomTo(18, { duration: 9000 });
    });
  }, []);

  return (
    <div style={{ height: '100%', position: 'relative' }}>
      <div
        id="map"
        ref={mapContainerRef}
        style={{
          position: 'relative',
          height: '100%',
          top: 0,
          bottom: 0,
          width: '100%'
        }}
      ></div>
      <button
        id="zoom"
        style={{
          display: 'block',
          position: 'absolute',
          top: '20px',
          left: 'calc(50% - 25%)',
          width: '50%',
          height: '40px',
          padding: '10px',
          border: 'none',
          borderRadius: '3px',
          fontSize: '12px',
          textAlign: 'center',
          color: '#fff',
          background: '#ee8a65'
        }}
      >
        Zoom to buildings
      </button>
    </div>
  );
};

export default MapboxExample;
```
