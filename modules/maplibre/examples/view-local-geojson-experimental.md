# view-local-geojson-experimental

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/maplibre-gl-js/test/examples/view-local-geojson-experimental.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>View local GeoJSON (experimental)</title>
    <meta property="og:description" content="View local GeoJSON with experimental File System Access API." />
    <meta property="og:category" content="Vector & GeoJSON" />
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
<style>
    #viewbutton {
        position: absolute;
        top: 0;
        left: 0;
    }
</style>
<div id="map"></div>
<button id="viewbutton">View local GeoJSON file</button>
<script type="module">
    import * as maplibregl from '../../dist/maplibre-gl-dev.mjs';

    const map = new maplibregl.Map({
        container: 'map',
        style: 'https://tiles.openfreemap.org/styles/bright',
        center: [-8.3226655, 53.7654751],
        zoom: 8
    });

    const viewbutton = document.getElementById('viewbutton');

    async function buttonClickHandler() {
        const [fileHandle] = await window.showOpenFilePicker({
            // allow only single file
            multiple: false,

            // apply filter for GeoJSON files
            types: [
                {
                    description: 'GeoJSON',
                    accept: {'application/geo+json': ['.geojson']}
                }
            ],

            // start in download directory
            startIn: 'downloads'
        });

        // get file handle and read content
        const file = await fileHandle.getFile();
        const contents = await file.text();

        // parse file as json and add as source to the map
        map.addSource('uploaded-source', {
            'type': 'geojson',
            'data': JSON.parse(contents)
        });

        map.addLayer({
            'id': 'uploaded-polygons',
            'type': 'fill',
            'source': 'uploaded-source',
            'paint': {
                'fill-color': '#888888',
                'fill-outline-color': 'red',
                'fill-opacity': 0.4
            },
            // filter for (multi)polygons; for also displaying linestrings
            // or points add more layers with different filters
            'filter': ['==', '$type', 'Polygon']
        });
    }

    if ('showOpenFilePicker' in window) {
        viewbutton.addEventListener('click', buttonClickHandler);
    } else {
        viewbutton.innerText =
            'Your browser does not support File System Access API';
        // If you want a fallback, try <input type="file">; but this uses classical file upload
    }
</script>
</body>
</html>
```
