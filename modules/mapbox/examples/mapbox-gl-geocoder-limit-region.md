# Limit geocoder results to a named region

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/mapbox-gl-geocoder-limit-region.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Limit geocoder results to a named region

This example uses the [mapbox-gl-geocoder](https://github.com/mapbox/mapbox-gl-geocoder) control to enable users to search for places using [Mapbox Geocoding API](https://docs.mapbox.com/api/search/geocoding/), limiting search results to a region.

When it uses `map.addControl` to add the control to the map, it creates a `MapboxGeocoder` object and defines restrictions for search results by using the [optional parameters](https://docs.mapbox.com/api/search/geocoding/#forward-geocoding) `countries`, `bbox`, and `filter`.

Search for a city like *Dalton* to see search results restricted to the specified region, New South Wales in Australia.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Limit geocoder results to a named region</title>
<meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
<link href="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.css" rel="stylesheet">
<script src="https://api.mapbox.com/mapbox-gl-js/v3.33.0/mapbox-gl.js"></script>
<style>
body { margin: 0; padding: 0; }
#map { position: absolute; top: 0; bottom: 0; width: 100%; }
</style>
</head>
<body>
<script src="https://api.mapbox.com/mapbox-gl-js/plugins/mapbox-gl-geocoder/v5.1.3/mapbox-gl-geocoder.min.js"></script>
<link rel="stylesheet" href="https://api.mapbox.com/mapbox-gl-js/plugins/mapbox-gl-geocoder/v5.1.3/mapbox-gl-geocoder.css" type="text/css">

<div id="map"></div>

<script>
    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/standard-satellite',
        center: [146.359, -32.648],
        zoom: 4
    });

    map.addControl(
        new MapboxGeocoder({
            accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
            useBrowserFocus: true,

            // Limit seach results to Australia.
            countries: 'au',

            // Use a bounding box to further limit results
            // to the geographic bounds representing the
            // region of New South Wales.
            bbox: [139.965, -38.03, 155.258, -27.839],

            // Apply a client-side filter to further limit results
            // to those strictly within the New South Wales region.
            filter: function (item) {
                // returns true if item contains New South Wales region
                return item.context.some((i) => {
                    // ID is in the form {index}.{id} per https://github.com/mapbox/carmen/blob/master/carmen-geojson.md
                    // This example searches for the `region`
                    // named `New South Wales`.
                    return (
                        i.id.split('.').shift() === 'region' &&
                        i.text === 'New South Wales'
                    );
                });
            },
            mapboxgl: mapboxgl
        })
    );
</script>

</body>
</html>
```

**React**

```jsx
import React, { useEffect, useRef } from 'react';
import * as mapboxgl from 'mapbox-gl/esm';
import MapboxGeocoder from '@mapbox/mapbox-gl-geocoder';

import 'mapbox-gl/dist/mapbox-gl.css';
import '@mapbox/mapbox-gl-geocoder/dist/mapbox-gl-geocoder.css';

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
      style: 'mapbox://styles/mapbox/standard-satellite',
      center: [146.359, -32.648],
      zoom: 4
    });

    mapRef.current.addControl(
      new MapboxGeocoder({
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        useBrowserFocus: true,
        countries: 'au',
        bbox: [139.965, -38.03, 155.258, -27.839],
        filter: function (item) {
          return item.context.some((i) => {
            return (
              i.id.split('.').shift() === 'region' &&
              i.text === 'New South Wales'
            );
          });
        },
        mapboxgl: mapboxgl
      })
    );

    return () => {
      mapRef.current.remove();
    };
  }, []);

  return <div ref={mapContainerRef} style={{ height: '100%' }} />;
};

export default MapboxExample;
```
