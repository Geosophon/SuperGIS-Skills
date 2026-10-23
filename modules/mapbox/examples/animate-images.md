# Animate a series of images

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/animate-images.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Animate a series of images

Use a series of [image sources](https://docs.mapbox.com/style-spec/reference/sources/#image) to create an animation.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Animate a series of images</title>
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
                theme: 'monochrome',
                lightPreset: 'night'
            }
        },
        maxZoom: 5.99,
        minZoom: 4,
        zoom: 5,
        center: [-75, 44]
    });

    const frameCount = 5;
    let currentImage = 0;

    function getPath() {
        return `https://docs.mapbox.com/mapbox-gl-js/assets/radar${currentImage}.gif`;
    }

    map.on('load', () => {
        map.addSource('radar', {
            type: 'image',
            url: getPath(),
            coordinates: [
                [-80.425, 46.437],
                [-71.516, 46.437],
                [-71.516, 37.936],
                [-80.425, 37.936]
            ]
        });
        map.addLayer({
            id: 'radar-layer',
            'type': 'raster',
            'source': 'radar',
            'paint': {
                'raster-fade-duration': 0,
                'raster-emissive-strength': 1
            }
        });

        setInterval(() => {
            currentImage = (currentImage + 1) % frameCount;
            map.getSource('radar').updateImage({ url: getPath() });
        }, 200);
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
      container: 'map',
      // Choose from Mapbox's core styles, or make your own style with Mapbox Studio
      style: 'mapbox://styles/mapbox/standard',
      config: {
        basemap: {
          theme: 'monochrome',
          lightPreset: 'night'
        }
      },
      maxZoom: 5.99,
      minZoom: 4,
      zoom: 5,
      center: [-75, 44]
    });

    const frameCount = 5;
    let currentImage = 0;

    function getPath() {
      return `https://docs.mapbox.com/mapbox-gl-js/assets/radar${currentImage}.gif`;
    }

    mapRef.current.on('load', () => {
      mapRef.current.addSource('radar', {
        type: 'image',
        url: getPath(),
        coordinates: [
          [-80.425, 46.437],
          [-71.516, 46.437],
          [-71.516, 37.936],
          [-80.425, 37.936]
        ]
      });
      mapRef.current.addLayer({
        id: 'radar-layer',
        type: 'raster',
        source: 'radar',
        paint: {
          'raster-fade-duration': 0,
          'raster-emissive-strength': 1
        }
      });

      setInterval(() => {
        currentImage = (currentImage + 1) % frameCount;
        mapRef.current.getSource('radar').updateImage({ url: getPath() });
      }, 200);
    });
  }, []);

  return (
    <div
      id="map"
      ref={mapContainerRef}
      style={{ width: '100%', height: '400px' }}
    ></div>
  );
};

export default MapboxExample;
```
