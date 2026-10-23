# Add 3D models using a GeoJSON source

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条公开示例的完整写法。不要从 mapbox-gl-js 仓库拷贝引擎源码。

出处：`https://docs.mapbox.com/mapbox-gl-js/example/add-3d-models-using-geojson-source.md`

> For the complete documentation index, see [llms.txt](https://docs.mapbox.com/mapbox-gl-js/llms.txt)

# Add 3D models using a GeoJSON source

This example demonstrates how to use a [`model`](https://docs.mapbox.com/style-spec/reference/layers/#model) layer with a GeoJSON source to display multiple instances of a glTF 3D model. The sample data contains a collection of wind turbines with their ID and operational status as GeoJSON features.

The model appearance is styled based on the turbine's operational status using expressions. Additionally, a [`symbol`](https://docs.mapbox.com/style-spec/reference/layers/#symbol) layer displays turbine IDs and status as text labels for turbines that are not operating normally.

> Example code:

**JavaScript**

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Add 3D models using a GeoJSON source</title>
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
    const style = {
        version: 8,
        imports: [
            {
                id: 'basemap',
                url: 'mapbox://styles/mapbox/standard',
                config: {
                    lightPreset: 'dusk',
                    showPointofInterestLabels: false,
                    showPlaceLabels: false,
                    showRoadLabels: false
                }
            }
        ],
        sources: {
            'mapbox-dem': {
                type: 'raster-dem',
                url: 'mapbox://mapbox.mapbox-terrain-dem-v1',
                tileSize: 512,
                maxzoom: 14
            },
            // Add GeoJSON source with locations of wind turbines
            //
            // Data is structured as following sample entry
            // {
            //     "id": 1,
            //     "type": "Feature",
            //     "properties": {
            //         "turbine_id": "ALP-01",
            //         "status": "ok"
            //     },
            //     "geometry": {
            //         "coordinates": [
            //             ...
            //         ],
            //         "type": "Point"
            //     }
            // }
            'wind-turbine-source': {
                'type': 'geojson',
                'data': 'https://docs.mapbox.com/mapbox-gl-js/assets/windpark-turbines.json'
            }
        },
        terrain: {
            source: 'mapbox-dem',
            exaggeration: 1
        },
        models: {
            // Add gltf model of turbine to be used by model layer
            'turbine':
                'https://docs.mapbox.com/mapbox-gl-js/assets/wind_turbine_static.glb'
        },
        layers: [
            // Add wind-turbine-source GeoJSON as source for model layer
            // Model instance is added for each feature.
            {
                'type': 'model',
                'source': 'wind-turbine-source',
                'paint': {
                    'model-scale': [1, 1, 1],
                    // Set model mix color to red and set mix intensity based on a features 'status' property.
                    // If a wind tubines status is not 'ok', the model is tinted with 'model-color' property
                    'model-color': '#ff4100',
                    'model-color-mix-intensity': [
                        'match',
                        ['get', 'status'],
                        'ok',
                        ['literal', 0.0],
                        ['literal', 1.0]
                    ],
                    'model-rotation': [0, 0, 100]
                },
                'id': 'turbine-models',
                'layout': {
                    'model-id': 'turbine'
                }
            },
            // Add symbol layer to display turbine IDs and status as text labels
            // Label is only shown for features when their status is not 'ok'.
            {
                'type': 'symbol',
                'source': 'wind-turbine-source',
                'id': 'turbine-labels',
                'filter': ['!=', ['get', 'status'], 'ok'],
                'layout': {
                    'text-field': [
                        'format',
                        ['get', 'turbine_id'],
                        { 'font-scale': 1.2, 'text-color': '#ffffff' },
                        '\n',
                        {},
                        ['get', 'status'],
                        { 'font-scale': 0.9, 'text-color': '#ffffff' }
                    ],
                    'text-font': [
                        'Open Sans Semibold',
                        'Arial Unicode MS Bold'
                    ],
                    'text-size': 12,
                    'text-anchor': 'top'
                },
                'paint': {
                    'text-color': '#ff4100',
                    'text-halo-color': '#aa0000',
                    'text-halo-width': 2
                }
            }
        ]
    };

    const map = (window.map = new mapboxgl.Map({
        // TO MAKE THE MAP APPEAR YOU MUST
        // ADD YOUR ACCESS TOKEN FROM
        // https://account.mapbox.com
        accessToken: 'YOUR_MAPBOX_ACCESS_TOKEN',
        container: 'map',
        projection: 'globe',
        style: style,
        center: [7.072584, 47.065591],
        zoom: 15.2,
        bearing: 152.2,
        pitch: 74
    }));
</script>

</body>
</html>
```
