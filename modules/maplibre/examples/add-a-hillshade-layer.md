# add-a-hillshade-layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/add-a-hillshade-layer.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Add a hillshade layer</title>
    <meta property="og:description" content="Add a simple hillshade layer." />
    <meta property="og:category" content="Terrain & Hillshade" />
    <meta property="og:order" content="2" />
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
<div id='map'></div>

<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    const map = new maplibregl.Map({
        container: 'map',
        zoom: 10,
        center: [11.491, 47.274],
        pitch: 0,
        renderWorldCopies: false,
        hash: true,
        style: {
            version: 8,
            sources: {
                hillshadeSource: {
                    type: 'raster-dem',
                    url: 'https://demotiles.maplibre.org/terrain-tiles/tiles.json',
                    tileSize: 256
                }
            },
            layers: [
                {
                    id: 'hillshade',
                    type: 'hillshade',
                    source: 'hillshadeSource',
                    paint: {
                        'hillshade-method': 'standard',
                        'hillshade-illumination-direction': 315,
                        'hillshade-shadow-color': '#000000',
                        'hillshade-highlight-color': '#FFFFFF',
                        'hillshade-accent-color': '#000000',
                        'hillshade-exaggeration': 0.5
                    }
                }
            ]
        },
        maxZoom: 18,
        maxPitch: 85
    });
</script>

</body>
</html>
```
