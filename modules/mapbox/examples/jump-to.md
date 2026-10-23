# Jump to a series of locations

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/jump-to.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Jump to a series of locations

Use the [`jumpTo` function](https://docs.mapbox.com/mapbox-gl-js/api/map/#map#jumpto) to showcase multiple locations.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Jump to a series of locations</title>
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
    const cityCoordinates = [
        [100.507, 13.745],
        [98.993, 18.793],
        [99.838, 19.924],
        [102.812, 17.408],
        [100.458, 7.001],
        [100.905, 12.935]
    ];

    const map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
        style: 'mapbox://styles/mapbox/standard',
        center: [100.507, 13.745],
        zoom: 9
    });

    map.on('load', () => {
        for (const [index, coordinate] of cityCoordinates.entries()) {
            setTimeout(() => {
                map.jumpTo({ center: coordinate });
            }, 2000 * index);
        }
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
    const cityCoordinates = [
      [100.507, 13.745],
      [98.993, 18.793],
      [99.838, 19.924],
      [102.812, 17.408],
      [100.458, 7.001],
      [100.905, 12.935]
    ];

    mapRef.current = new mapboxgl.Map({
      // TO MAKE THE MAP APPEAR YOU MUST
      // ADD YOUR ACCESS TOKEN FROM
      // https://account.mapbox.com
      accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
      container: mapContainerRef.current,
      style: 'mapbox://styles/mapbox/standard',
      center: [100.507, 13.745],
      zoom: 9
    });

    mapRef.current.on('load', () => {
      cityCoordinates.forEach((coordinate, index) => {
        setTimeout(() => {
          mapRef.current.jumpTo({ center: coordinate });
        }, 2000 * index);
      });
    });

    return () => mapRef.current.remove();
  }, []);

  return <div ref={mapContainerRef} style={{ height: '100%' }}></div>;
};

export default MapboxExample;
```
