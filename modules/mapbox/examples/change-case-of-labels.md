# Change the case of labels

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/change-case-of-labels.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Change the case of labels

Use the [`upcase`](https://docs.mapbox.com/style-spec/reference/expressions/#upcase) and [`downcase`](https://docs.mapbox.com/style-spec/reference/expressions/#downcase) expressions to change the case of labels.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Change the case of labels</title>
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
        center: [-116.231, 43.604], // starting position [lng, lat]
        zoom: 11 // starting zoom
    });

    map.on('load', () => {
        // data from opendata.cityofboise.org/
        map.addSource('off-leash-areas', {
            'type': 'geojson',
            'data': 'https://docs.mapbox.com/mapbox-gl-js/assets/boise.geojson'
        });
        map.addLayer({
            'id': 'off-leash-areas',
            'type': 'symbol',
            'source': 'off-leash-areas',
            'layout': {
                'text-field': [
                    'format',
                    ['upcase', ['get', 'FacilityName']],
                    { 'font-scale': 0.8 },
                    '\n',
                    {},
                    ['downcase', ['get', 'Comments']],
                    { 'font-scale': 0.6 }
                ],
                'text-font': ['Open Sans Semibold', 'Arial Unicode MS Bold']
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
      style: 'mapbox://styles/mapbox/standard', // style URL
      center: [-116.231, 43.604],
      zoom: 11
    });

    mapRef.current.on('load', () => {
      mapRef.current.addSource('off-leash-areas', {
        type: 'geojson',
        data: 'https://docs.mapbox.com/mapbox-gl-js/assets/boise.geojson'
      });
      mapRef.current.addLayer({
        id: 'off-leash-areas',
        type: 'symbol',
        source: 'off-leash-areas',
        layout: {
          'text-field': [
            'format',
            ['upcase', ['get', 'FacilityName']],
            { 'font-scale': 0.8 },
            '\n',
            {},
            ['downcase', ['get', 'Comments']],
            { 'font-scale': 0.6 }
          ],
          'text-font': ['Open Sans Semibold', 'Arial Unicode MS Bold']
        }
      });
    });
  }, []);

  return <div ref={mapContainerRef} id="map" style={{ height: '100%' }}></div>;
};

export default MapboxExample;
```
