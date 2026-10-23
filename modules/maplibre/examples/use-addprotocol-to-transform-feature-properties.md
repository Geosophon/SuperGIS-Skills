# use-addprotocol-to-transform-feature-properties

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/use-addprotocol-to-transform-feature-properties.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Use addProtocol to Transform Feature Properties</title>
    <meta property="og:description" content="Reverse country names with addProtocol in plain JavaScript." />
    <meta property="og:category" content="Plugins & Integrations" />
    <meta property="og:created" content="2025-06-25" />
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="../../dist/maplibre-gl.css" />

    <style>
        body { margin: 0; padding: 0; }
        html, body, #map { height: 100%; }
    </style>
</head>
<body>
    <div id="map"></div>
    <script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

        import Protobuf from 'https://unpkg.com/pbf@4.0.1/index.js';
        import {VectorTile} from 'https://esm.run/@mapbox/vector-tile@2.0.3/index.js';
        import tileToProtobuf from 'https://esm.run/vt-pbf@3.1.3/index.js';

        const protocol = 'reverse';
        maplibregl.addProtocol(protocol, (request) => {
            const url = request.url.replace(protocol + '://', '');
            return fetch(url)
                .then((response) => response.arrayBuffer())
                .then((data) => new VectorTile(new Protobuf(data)))
                .then((tile) => ({
                    layers: Object.entries(tile.layers).reduce((acc, [layerId, layer]) => ({
                        ...acc,
                        [layerId]: {
                            ...layer,
                            feature: (index) => {
                                const feature = layer.feature(index);
                                if (feature.properties && typeof feature.properties['NAME'] === 'string') {
                                    feature.properties['NAME'] = feature.properties['NAME'].split('').reverse().join('');
                                }
                                if (feature.properties && typeof feature.properties['ABBREV'] === 'string') {
                                    feature.properties['ABBREV'] = feature.properties['ABBREV'].split('').reverse().join('');
                                }
                                return feature;
                            }
                        }
                    }), {})
                }))
                .then((tile) => tileToProtobuf(tile).buffer)
                .then((data) => ({ data }));
        });

        const map = new maplibregl.Map({
            container: 'map',
            style: 'https://demotiles.maplibre.org/style.json',
            center: [8, 47],
            zoom: 5,
            hash: 'map'
        });

        map.setTransformRequest((url, resourceType) => {
            if (url.startsWith('https://demotiles.maplibre.org/tiles/') && resourceType === 'Tile') {
                return { url: protocol + '://' + url };
            }
            return undefined;
        });
    </script>
</body>
</html>
```
