# Add a patterned line to a map

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/line-pattern.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Add a patterned line to a map

> **Note (new): Feature available in Mapbox GL JS v3.6. or higher**
> 
> To use this feature your application must use Mapbox GL JS v3.6 or any later releases. Learn how to migrate in our [migrate to v3 guide](https://docs.mapbox.com/mapbox-gl-js/guides/migrate/)

This example creates a continuous line on a `line` layer and uses the `line-pattern` and `line-join` properties to add a continuous pattern to the geometry. The line geometry is then added to the map using a `GeoJSON` source with `lineMetrics` property enabled.

A `line-width` expression is also added to keep the line width constant in tile space at each zoom level and keep a consistent aspect ratio for the pattern. This is accomplished by using an [exponential interpolation expression](https://docs.mapbox.com/style-spec/reference/expressions/#interpolate).

In Mapbox GL JS v3.6, a new `line-join` mode was added for use with line patterns. This mode allows you disable line joins, which improves the rendering of certain patterns where distortion was present before. To achieve this improvement for lines, like the one in the example, set the mode to `line-join: none`.

> **Note (warning): Supported File Types**
> 
> Only `.png`, `.jpg` and `.webp` formats are supported when loading images into a style at runtime using [`map.loadImage()`](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#loadimage). Other file types like `.svg` are not supported.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Add a patterned line to a map</title>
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
    const map = (window.map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        center: [13.38879, 52.5191],
        zoom: 16.9,
        pitch: 30,
        bearing: 50,
        style: 'mapbox://styles/mapbox/standard',
        minZoom: 15,
        maxZoom: 22
    }));

    map.on('style.load', () => {
        map.loadImage(
            'https://docs.mapbox.com/mapbox-gl-js/assets/pattern-dot.png',
            (error, image) => {
                if (error) throw error;

                map.addImage('pattern-dot', image);

                map.addSource('route-data', {
                    type: 'geojson',
                    lineMetrics: true,
                    data: {
                        'type': 'Feature',
                        'properties': {},
                        'geometry': {
                            'coordinates': [
                                [13.390297, 52.518188],
                                [13.39042, 52.518201],
                                [13.390322, 52.518754],
                                [13.388698, 52.518654],
                                [13.388707, 52.518714],
                                [13.3887, 52.518762],
                                [13.388707, 52.518824],
                                [13.388574, 52.519737],
                                [13.388518, 52.519735],
                                [13.388459, 52.519845],
                                [13.388546, 52.519848],
                                [13.388638, 52.51987],
                                [13.389079, 52.519895],
                                [13.38907, 52.519935]
                            ],
                            'type': 'LineString'
                        }
                    }
                });

                const lineBaseWidth = 14;

                map.addLayer({
                    id: 'route-line',
                    type: 'line',
                    source: 'route-data',
                    slot: 'middle',
                    layout: {
                        'line-join': 'none'
                    },
                    paint: {
                        'line-pattern': 'pattern-dot',
                        'line-width': [
                            'interpolate',
                            ['exponential', 2],
                            ['zoom'],
                            0,
                            lineBaseWidth * 1,
                            0.9999,
                            lineBaseWidth * 2,
                            1,
                            lineBaseWidth * 1,
                            1.9999,
                            lineBaseWidth * 2,
                            2,
                            lineBaseWidth * 1,
                            2.9999,
                            lineBaseWidth * 2,
                            3,
                            lineBaseWidth * 1,
                            3.9999,
                            lineBaseWidth * 2,
                            4,
                            lineBaseWidth * 1,
                            4.9999,
                            lineBaseWidth * 2,
                            5,
                            lineBaseWidth * 1,
                            5.9999,
                            lineBaseWidth * 2,
                            6,
                            lineBaseWidth * 1,
                            6.9999,
                            lineBaseWidth * 2,
                            7,
                            lineBaseWidth * 1,
                            7.9999,
                            lineBaseWidth * 2,
                            8,
                            lineBaseWidth * 1,
                            8.9999,
                            lineBaseWidth * 2,
                            9,
                            lineBaseWidth * 1,
                            9.9999,
                            lineBaseWidth * 2,
                            10,
                            lineBaseWidth * 1,
                            10.9999,
                            lineBaseWidth * 2,
                            11,
                            lineBaseWidth * 1,
                            11.9999,
                            lineBaseWidth * 2,
                            12,
                            lineBaseWidth * 1,
                            12.9999,
                            lineBaseWidth * 2,
                            13,
                            lineBaseWidth * 1,
                            13.9999,
                            lineBaseWidth * 2,
                            14,
                            lineBaseWidth * 1,
                            14.9999,
                            lineBaseWidth * 2,
                            15,
                            lineBaseWidth * 1,
                            15.9999,
                            lineBaseWidth * 2,
                            16,
                            lineBaseWidth * 1,
                            16.9999,
                            lineBaseWidth * 2,
                            17,
                            lineBaseWidth * 1,
                            17.9999,
                            lineBaseWidth * 2,
                            18,
                            lineBaseWidth * 1,
                            18.9999,
                            lineBaseWidth * 2,
                            19,
                            lineBaseWidth * 1,
                            19.9999,
                            lineBaseWidth * 2,
                            20,
                            lineBaseWidth * 1,
                            20.9999,
                            lineBaseWidth * 2,
                            21,
                            lineBaseWidth * 1,
                            22,
                            lineBaseWidth * 2
                        ]
                    }
                });
            }
        );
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
      center: [13.38879, 52.5191],
      zoom: 16.9,
      pitch: 30,
      bearing: 50,
      style: 'mapbox://styles/mapbox/standard',
      minZoom: 15,
      maxZoom: 22
    });

    mapRef.current.on('style.load', () => {
      mapRef.current.loadImage(
        'https://docs.mapbox.com/mapbox-gl-js/assets/pattern-dot.png',
        (error, image) => {
          if (error) throw error;

          mapRef.current.addImage('pattern-dot', image);

          mapRef.current.addSource('route-data', {
            type: 'geojson',
            lineMetrics: true,
            data: {
              type: 'Feature',
              properties: {},
              geometry: {
                coordinates: [
                  [13.390297, 52.518188],
                  [13.39042, 52.518201],
                  [13.390322, 52.518754],
                  [13.388698, 52.518654],
                  [13.388707, 52.518714],
                  [13.3887, 52.518762],
                  [13.388707, 52.518824],
                  [13.388574, 52.519737],
                  [13.388518, 52.519735],
                  [13.388459, 52.519845],
                  [13.388546, 52.519848],
                  [13.388638, 52.51987],
                  [13.389079, 52.519895],
                  [13.38907, 52.519935]
                ],
                type: 'LineString'
              }
            }
          });

          const lineBaseWidth = 14;

          mapRef.current.addLayer({
            id: 'route-line',
            type: 'line',
            source: 'route-data',
            slot: 'middle',
            layout: {
              'line-join': 'none'
            },
            paint: {
              'line-pattern': 'pattern-dot',
              'line-width': [
                'interpolate',
                ['exponential', 2],
                ['zoom'],
                0,
                lineBaseWidth * 1,
                0.9999,
                lineBaseWidth * 2,
                1,
                lineBaseWidth * 1,
                1.9999,
                lineBaseWidth * 2,
                2,
                lineBaseWidth * 1,
                2.9999,
                lineBaseWidth * 2,
                3,
                lineBaseWidth * 1,
                3.9999,
                lineBaseWidth * 2,
                4,
                lineBaseWidth * 1,
                4.9999,
                lineBaseWidth * 2,
                5,
                lineBaseWidth * 1,
                5.9999,
                lineBaseWidth * 2,
                6,
                lineBaseWidth * 1,
                6.9999,
                lineBaseWidth * 2,
                7,
                lineBaseWidth * 1,
                7.9999,
                lineBaseWidth * 2,
                8,
                lineBaseWidth * 1,
                8.9999,
                lineBaseWidth * 2,
                9,
                lineBaseWidth * 1,
                9.9999,
                lineBaseWidth * 2,
                10,
                lineBaseWidth * 1,
                10.9999,
                lineBaseWidth * 2,
                11,
                lineBaseWidth * 1,
                11.9999,
                lineBaseWidth * 2,
                12,
                lineBaseWidth * 1,
                12.9999,
                lineBaseWidth * 2,
                13,
                lineBaseWidth * 1,
                13.9999,
                lineBaseWidth * 2,
                14,
                lineBaseWidth * 1,
                14.9999,
                lineBaseWidth * 2,
                15,
                lineBaseWidth * 1,
                15.9999,
                lineBaseWidth * 2,
                16,
                lineBaseWidth * 1,
                16.9999,
                lineBaseWidth * 2,
                17,
                lineBaseWidth * 1,
                17.9999,
                lineBaseWidth * 2,
                18,
                lineBaseWidth * 1,
                18.9999,
                lineBaseWidth * 2,
                19,
                lineBaseWidth * 1,
                19.9999,
                lineBaseWidth * 2,
                20,
                lineBaseWidth * 1,
                20.9999,
                lineBaseWidth * 2,
                21,
                lineBaseWidth * 1,
                22,
                lineBaseWidth * 2
              ]
            }
          });
        }
      );
    });
  }, []);

  return <div id="map" style={{ height: '100%' }} ref={mapContainerRef} />;
};

export default MapboxExample;
```
