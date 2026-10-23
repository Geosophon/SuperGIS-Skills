# Supplement forward geocoding search results with another data source

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/forward-geocode-custom-data.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Supplement forward geocoding search results with another data source

This example adds a geocoding control on top of a web map and supplements the place data available through the [Mapbox Geocoding API](https://docs.mapbox.com/api/search/geocoding/) with custom data from a local data source.

Custom data is loaded into the example using the `customData` GeoJSON object. The `forwardGeocoder` function takes a user's query string and performs local geocoding to supplement Mapbox Geocoding API results with results from `customData`, adding a tree emoji (🌲) as a prefix for custom data results. Finally, it uses `.addControl` to add the [mapbox-gl-geocoder](https://github.com/mapbox/mapbox-gl-geocoder) plugin to the map, with the `localGeocoder` option defined as the `forwardGeocoder` function.

Search for *Lincoln Park* to see a custom feature appear as a search result.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Supplement forward geocoding search results with another data source</title>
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
        style: 'mapbox://styles/mapbox/standard',
        config: {
            basemap: {
                theme: 'monochrome',
                lightPreset: 'night'
            }
        },
        center: [-87.6244, 41.8756],
        zoom: 13
    });

    // Load custom data to supplement the search results.
    const customData = {
        'features': [
            {
                'type': 'Feature',
                'properties': {
                    'title': 'Lincoln Park is special'
                },
                'geometry': {
                    'coordinates': [-87.637596, 41.940403],
                    'type': 'Point'
                }
            },
            {
                'type': 'Feature',
                'properties': {
                    'title': 'Burnham Park is special'
                },
                'geometry': {
                    'coordinates': [-87.603735, 41.829985],
                    'type': 'Point'
                }
            },
            {
                'type': 'Feature',
                'properties': {
                    'title': 'Millennium Park is special'
                },
                'geometry': {
                    'coordinates': [-87.622554, 41.882534],
                    'type': 'Point'
                }
            }
        ],
        'type': 'FeatureCollection'
    };

    function forwardGeocoder(query) {
        const matchingFeatures = [];
        for (const feature of customData.features) {
            // Handle queries with different capitalization
            // than the source data by calling toLowerCase().
            if (
                feature.properties.title
                    .toLowerCase()
                    .includes(query.toLowerCase())
            ) {
                // Add a tree emoji as a prefix for custom
                // data results using carmen geojson format:
                // https://github.com/mapbox/carmen/blob/master/carmen-geojson.md
                feature['place_name'] = `🌲 ${feature.properties.title}`;
                feature['center'] = feature.geometry.coordinates;
                feature['place_type'] = ['park'];
                matchingFeatures.push(feature);
            }
        }
        return matchingFeatures;
    }

    // Add the control to the map.
    map.addControl(
        new MapboxGeocoder({
            accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
            localGeocoder: forwardGeocoder,
            useBrowserFocus: true,
            zoom: 14,
            placeholder: 'Enter search e.g. Lincoln Park',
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
      style: 'mapbox://styles/mapbox/standard',
      config: {
        basemap: {
          theme: 'monochrome',
          lightPreset: 'night'
        }
      },
      center: [-87.6244, 41.8756],
      zoom: 13
    });

    const customData = {
      features: [
        {
          type: 'Feature',
          properties: {
            title: 'Lincoln Park is special'
          },
          geometry: {
            coordinates: [-87.637596, 41.940403],
            type: 'Point'
          }
        },
        {
          type: 'Feature',
          properties: {
            title: 'Burnham Park is special'
          },
          geometry: {
            coordinates: [-87.603735, 41.829985],
            type: 'Point'
          }
        },
        {
          type: 'Feature',
          properties: {
            title: 'Millennium Park is special'
          },
          geometry: {
            coordinates: [-87.622554, 41.882534],
            type: 'Point'
          }
        }
      ],
      type: 'FeatureCollection'
    };

    function forwardGeocoder(query) {
      const matchingFeatures = [];
      for (const feature of customData.features) {
        if (
          feature.properties.title.toLowerCase().includes(query.toLowerCase())
        ) {
          feature['place_name'] = `🌲 ${feature.properties.title}`;
          feature['center'] = feature.geometry.coordinates;
          feature['place_type'] = ['park'];
          matchingFeatures.push(feature);
        }
      }
      return matchingFeatures;
    }

    mapRef.current.addControl(
      new MapboxGeocoder({
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        useBrowserFocus: true,
        localGeocoder: forwardGeocoder,
        zoom: 14,
        placeholder: 'Enter search e.g. Lincoln Park',
        mapboxgl: mapboxgl
      })
    );

    return () => mapRef.current.remove();
  }, []);

  return <div id="map" ref={mapContainerRef} style={{ height: '100%' }} />;
};

export default MapboxExample;
```
