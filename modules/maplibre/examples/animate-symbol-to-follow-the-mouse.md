# animate-symbol-to-follow-the-mouse

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/animate-symbol-to-follow-the-mouse.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <title>Animate symbol to follow the mouse</title>
    <meta property="og:description" content="Animate symbol to follow the mouse." />
    <meta property="og:category" content="Events & Queries" />
    <meta property="og:created" content="2025-06-25" />
    <meta charset='utf-8'>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel='stylesheet' href='../../dist/maplibre-gl.css' />

    <style>
        body {
            margin: 0;
            padding: 0;
        }

        html,
        body,
        #map {
            height: 100%;
        }
    </style>
</head>

<body>
    <div id="map"></div>
    <script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

        const map = new maplibregl.Map({
            container: 'map',
            projection: {type: 'globe'},
            style: 'https://demotiles.maplibre.org/style.json',
            center: [0, 0],
            zoom: 2
        });

        map.on('mousemove', (e) => {
            const lngLat = e.lngLat.wrap();
            const pointSource = map.getSource('point');

            if (pointSource && lngLat.lng && lngLat.lat) {
                pointSource.setData({
                    'type': 'Point',
                    'coordinates': [lngLat.lng, lngLat.lat]
                });
            }
        });
        map.addControl(new maplibregl.GlobeControl());

        map.on('load', () => {

            map.addSource('point', {
                'type': 'geojson',
                'data': {
                    'type': 'Point',
                    'coordinates': [0, 0]
                }
            });

            map.addLayer({
                'id': 'point',
                'source': 'point',
                'type': 'circle',
                'paint': {
                    'circle-radius': 10,
                    'circle-color': '#007cbf'
                }
            });
        });
    </script>
</body>

</html>
```
