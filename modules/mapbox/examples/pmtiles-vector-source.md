# Add a PMTiles vector source

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/pmtiles-vector-source.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Add a PMTiles vector source

This example shows how to add a [PMTiles](https://github.com/protomaps/PMTiles) vector tile source to a map. After the vector source is added, its features are displayed using a [circle](https://docs.mapbox.com/style-spec/reference/layers/#circle) layer.

PMTiles is a single-file format for storing and serving tiled geospatial data, including vector tiles. Individual tiles are requested using HTTP range requests, which allows for efficient retrieval of only the necessary data. PMTiles can be hosted on any static file server, such as Amazon S3 or GitHub Pages.

Mapbox GL JS automatically detects PMTiles vector source by the `.pmtiles` file extension in a vector source's `url` property.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Add a PMTiles vector source</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<div id="map"></div>
<script>
    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        style: 'mapbox://styles/mapbox/standard',
        // Configure the Mapbox Standard style to use the monochrome basemap theme with the night light preset
        config: {
            basemap: {
                theme: 'monochrome',
                lightPreset: 'night'
            }
        },
        zoom: 1.78,
        center: [-103.64548, 51.14245]
    });

    map.on('load', () => {
        // Add a vector source from a PMTiles file including USGS earthquake data from April 2026
        map.addSource('pmtiles-earthquakes', {
            type: 'vector',
            url: 'https://docs.mapbox.com/mapbox-gl-js/assets/earthquakes.pmtiles'
        });

        // Add a circle layer to visualize the earthquake data
        map.addLayer({
            id: 'pmtiles-vector-layer',
            type: 'circle',
            source: 'pmtiles-earthquakes',
            'source-layer': 'earthquakes', // Replace with your source layer name
            paint: {
                'circle-color': 'transparent',
                'circle-stroke-color': 'teal',
                'circle-stroke-width': 0.5,
                'circle-radius': 3,
                'circle-emissive-strength': 1
            }
        });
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
      container: mapContainerRef.current,
      style: 'mapbox://styles/mapbox/standard',
      // Configure the Mapbox Standard style to use the monochrome basemap theme with the night light preset
      config: {
        basemap: {
          theme: 'monochrome',
          lightPreset: 'night'
        }
      },
      zoom: 1.78,
      center: [-103.64548, 51.14245]
    });

    mapRef.current.on('load', () => {
      // Add a vector source from a PMTiles file including USGS earthquake data from April 2026
      mapRef.current.addSource('pmtiles-earthquakes', {
        type: 'vector',
        url: 'https://docs.mapbox.com/mapbox-gl-js/assets/earthquakes.pmtiles'
      });

      // Add a circle layer to visualize the earthquake data
      mapRef.current.addLayer({
        id: 'pmtiles-vector-layer',
        type: 'circle',
        source: 'pmtiles-earthquakes',
        'source-layer': 'earthquakes',
        paint: {
          'circle-color': 'transparent',
          'circle-stroke-color': 'teal',
          'circle-stroke-width': 0.5,
          'circle-radius': 3,
          'circle-emissive-strength': 1
        }
      });
    });

    return () => mapRef.current.remove();
  }, []);

  return <div id="map" ref={mapContainerRef} style={{ height: '100%' }}></div>;
};

export default MapboxExample;
```
