# customize-the-map-transform-constrain

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/customize-the-map-transform-constrain.html`

## 页面

```html
<!DOCTYPE html>
<html lang='en'>
<head>
    <title>Customize the map transform constrain</title>
    <meta property='og:description' content='Customize the constrain callback of the map transform. For example, to allow users to underzoom and overpan the bounds.' />
    <meta property="og:category" content="Camera & Animation" />
    <meta property="og:created" content="2025-10-13" />
    <meta charset='utf-8'>
    <meta name='viewport' content='width=device-width, initial-scale=1'>
    <link rel='stylesheet' href='../../dist/maplibre-gl.css' />

    <style>
        body {
            margin: 0;
            padding: 0;
            background: repeating-conic-gradient(#000 0 25%, #444 0 50%) 50% / 32px 32px;
        }
        html, body, #map { height: 100%; }
    </style>
</head>
<body>
<div id='map'></div>
<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    function customTransformConstrain(lngLat, zoom) {
        return {center: lngLat, zoom: zoom ?? 0}
    };

    const map = new maplibregl.Map({
        container: 'map',
        renderWorldCopies: false,
        transformConstrain: customTransformConstrain,
        zoom: -2,
        center: [360, 0],
        style: {
            version: 8,
            sources: {
                rgb: {
                    type: 'raster',
                    tiles: ['https://a.tile.openstreetmap.org/{z}/{x}/{y}.png'],
                    tileSize: 256,
                    attribution: '&copy; OpenStreetMap Contributors',
                    maxzoom: 19
                },
            },
            layers: [{id: 'rgb', type: 'raster', source: 'rgb'}]
        },
    });
</script>
</body>
</html>
```
