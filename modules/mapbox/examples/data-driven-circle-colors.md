# Style circles with a data-driven property

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/data-driven-circle-colors.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Style circles with a data-driven property

This example adds circles to a map to represent individual responses to the 2010 U.S. Census, and then sets the color of each circle according to the `ethnicity` property for each point.

The point features in [the vector tileset source](https://console.mapbox.com/studio/tilesets/examples.8fgz4egr/#12/37.75334/-122.47559) each have an `ethnicity` property, as shown in this sample feature:

```json
{
  "type": "Feature",
  "properties": {
    "ethnicity": "Asian"
  },
  "geometry": {
    "type": "Point",
    "coordinates": [-122.447303, 37.753574]
  }
}
```

The example uses a [`match`](https://docs.mapbox.com/style-spec/reference/expressions/#match) data expression to set the [`circle-color`](https://docs.mapbox.com/style-spec/reference/layers/#paint-circle-circle-color) paint property for each point, using `#fbb03b` for `White`, `#223b53` for `Black`, `#e55e5e` for `Hispanic`, `#3bb2d0` for `Asian`, and `#ccc` for any other value.

> **Note: Use a custom tileset**
> 
> This example uses 2010 U.S. Census data uploaded to Mapbox as a vector tileset. This data is not updated or maintained and **should not be used in production applications.** If you're interested in creating an application that uses U.S. Census data, you can download a Shapefile from [census.gov's data portal](https://www.census.gov/geographies/mapping-files.html) and upload it from your [Data Workbench](https://console.mapbox.com/studio/data-workbench/).

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Style circles with a data-driven property</title>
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
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/standard',
        config: {
            basemap: {
                theme: 'monochrome'
            }
        },
        zoom: 12,
        center: [-122.4473, 37.7535]
    });

    map.on('load', () => {
        // Add the vector tileset as a source.
        map.addSource('ethnicity', {
            type: 'vector',
            url: 'mapbox://examples.8fgz4egr'
        });
        map.addLayer({
            'id': 'population',
            'type': 'circle',
            'slot': 'middle',
            'source': 'ethnicity',
            'source-layer': 'sf2010',
            'paint': {
                // Make circles larger as the user zooms from z12 to z22.
                'circle-radius': [
                    'interpolate',
                    ['exponential', 1.75],
                    ['zoom'],
                    12,
                    2,
                    22,
                    180
                ],
                // Color circles by ethnicity, using a `match` expression.
                'circle-color': [
                    'match',
                    ['get', 'ethnicity'],
                    'White',
                    '#fbb03b',
                    'Black',
                    '#223b53',
                    'Hispanic',
                    '#e55e5e',
                    'Asian',
                    '#3bb2d0',
                    /* other */ '#ccc'
                ]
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
      config: {
        basemap: {
          theme: 'monochrome'
        }
      },
      zoom: 12,
      center: [-122.4473, 37.7535]
    });

    mapRef.current.on('load', () => {
      mapRef.current.addSource('ethnicity', {
        type: 'vector',
        url: 'mapbox://examples.8fgz4egr'
      });

      mapRef.current.addLayer({
        id: 'population',
        type: 'circle',
        slot: 'middle',
        source: 'ethnicity',
        'source-layer': 'sf2010',
        paint: {
          'circle-radius': [
            'interpolate',
            ['exponential', 1.75],
            ['zoom'],
            12,
            2,
            22,
            180
          ],
          'circle-color': [
            'match',
            ['get', 'ethnicity'],
            'White',
            '#fbb03b',
            'Black',
            '#223b53',
            'Hispanic',
            '#e55e5e',
            'Asian',
            '#3bb2d0',
            '#ccc'
          ]
        }
      });
    });
  }, []);

  return <div id="map" ref={mapContainerRef} style={{ height: '100%' }}></div>;
};

export default MapboxExample;
```
