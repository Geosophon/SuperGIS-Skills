# sync-movement-of-multiple-maps

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/sync-movement-of-multiple-maps.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Sync movement of multiple maps</title>
    <meta property="og:description" content="Synchronize MapLibre GL JS maps with the sync-move plugin." />
    <meta property="og:category" content="Plugins & Integrations" />
    <meta property="og:created" content="2025-06-25" />
    <meta charset='utf-8'>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel='stylesheet' href='../../dist/maplibre-gl.css' />

    <script src="https://unpkg.com/@mapbox/mapbox-gl-sync-move@0.3.1"></script>

    <style>
        body { margin: 0; padding: 0; }
        html, body { height: 100%; }
        #map1, #map2, #map3 { height: 100%; width: 100%; }
        .maps {
            display: flex;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body>
    <div class="maps">
    <div id="map1"></div>
    <div id="map2"></div>
    <div id="map3"></div>
    </div>
<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    const map1 = new maplibregl.Map({
        container: 'map1',
        style: 'https://demotiles.maplibre.org/style.json',
        center: [0, 0],
        zoom: 1,
        maplibreLogo: true
    });
    const map2 = new maplibregl.Map({
        container: 'map2',
        style: 'https://basemaps.cartocdn.com/gl/positron-gl-style/style.json',
        center: [0, 0],
        zoom: 1,
        maplibreLogo: true
    });
    const map3 = new maplibregl.Map({
        container: 'map3',
        style: 'https://basemaps.cartocdn.com/gl/dark-matter-gl-style/style.json',
        center: [0, 0],
        zoom: 1,
        maplibreLogo: true
    });

    syncMaps(map1, map2, map3);
</script>
</body>
</html>
```
