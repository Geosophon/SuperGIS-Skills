# add-a-wms-source

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/add-a-wms-source.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Add a WMS source</title>
    <meta property="og:description" content="Add an external Web Map Service raster layer to the map using addSource's tiles option." />
    <meta property="og:category" content="Raster & Imagery" />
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
<div id="map"></div>
<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    const map = new maplibregl.Map({
        container: 'map',
        style: {
            version: 8,
            sources: {
                'wms-test-source': {
                    type: 'raster',
                    // use the tiles option to specify a WMS tile source URL
                    // https://maplibre.org/maplibre-style-spec/sources/
                    tiles: [
                        'https://ows.terrestris.de/osm/service?service=WMS&request=GetMap&version=1.1.1&layers=TOPO-WMS%2COSM-Overlay-WMS&styles=&format=image%2Fpng&transparent=true&info_format=text%2Fhtml&tiled=false&srs=EPSG:3857&bbox={bbox-epsg-3857}&width=256&height=256'
                    ],
                    tileSize: 256
                }
            },
            layers: [{
                id: 'wms-test-layer',
                type: 'raster',
                source: 'wms-test-source',
                paint: {}
            }]
        },
        zoom: 8,
        center: [-74.5447, 40.6892]
    });
</script>
</body>
</html>
```
