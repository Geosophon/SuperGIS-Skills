# Add a georeferenced image

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/georeference-imagery.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Add a georeferenced image

This example overlays a georeferenced historical image on top of a Mapbox map.

**Georeferencing** is the process of assigning geographic coordinates to a raster image to define its location in the world based on a map coordinate system.

The georeferenced image used in this example is from a [historical map of Portland, Oregon](https://www.loc.gov/resource/g4293m.la000694/) provided by the [Library of Congress](https://www.loc.gov/). You can georeference using a free, open-source tool like QGIS. To learn more, see the [QGIS georeferencing tutorial](http://www.qgistutorials.com/en/docs/3/georeferencing_basics.html). To use a georeferenced image in a Mapbox map, [upload it as a tileset](https://docs.mapbox.com/console-tools/data-workbench/#what-is-a-tileset) to Mapbox, then add it to your map using [`addSource`](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#addsource).

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Add a georeferenced image</title>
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
        container: 'map', // container ID
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/standard', // style URL
        center: [-122.619991, 45.536023], // starting position [lng, lat]
        zoom: 10.5 // starting zoom
    });

    map.on('load', () => {
        map.addSource('portland', {
            'type': 'raster',
            'url': 'mapbox://examples.32xkp0wd'
        });

        map.addLayer({
            'id': 'portland',
            'source': 'portland',
            'type': 'raster'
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
      center: [-122.619991, 45.536023],
      zoom: 10.5
    });

    mapRef.current.on('load', () => {
      mapRef.current.addSource('portland', {
        type: 'raster',
        url: 'mapbox://examples.32xkp0wd'
      });

      mapRef.current.addLayer({
        id: 'portland',
        source: 'portland',
        type: 'raster'
      });
    });

    return () => mapRef.current.remove();
  }, []);

  return <div ref={mapContainerRef} id="map" style={{ height: '100%' }}></div>;
};

export default MapboxExample;
```
