# add-a-vector-tile-source

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/add-a-vector-tile-source.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Add a vector tile source</title>
    <meta property="og:description" content="Add a vector source to a map." />
    <meta property="og:category" content="Vector & GeoJSON" />
    <meta property="og:order" content="1" />
    <meta property="og:created" content="2025-06-25" />
    <meta charset='utf-8'>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel='stylesheet' href='../../dist/maplibre-gl.css' />

    <style>
        body { margin: 0; padding: 0; }
        html, body, #map { height: 100%; }
    </style>
</head>
<body>
<div id="map"></div>
<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    const map = new maplibregl.Map({
        container: 'map',
        style: 'https://tiles.openfreemap.org/styles/bright',
        zoom: 13,
        center: [-122.447303, 37.753574]
    });

    map.on('load', () => {
        map.addSource('contours', {
            type: 'vector',
            url:
                'https://api.maptiler.com/tiles/contours/tiles.json?key=YOUR_TOKEN'
        });
        map.addLayer({
            'id': 'contour-lines',
            'type': 'line',
            'source': 'contours',
            'source-layer': 'contour',
            'layout': {
                'line-join': 'round',
                'line-cap': 'round'
            },
            'paint': {
                'line-color': '#ff69b4',
                'line-width': 1
            }
        });

        map.addLayer({
            'id': 'contour-labels',
            'type': 'symbol',
            'source': 'contours',
            'source-layer': 'contour',
            "layout": {
              "text-field": "{height}",
              "symbol-placement": "line",
              "text-font": ["Noto Sans Regular"],
            },
            'paint': {
                'text-color': '#ff69b4',
            }
        });
    });
</script>
</body>
</html>
```
