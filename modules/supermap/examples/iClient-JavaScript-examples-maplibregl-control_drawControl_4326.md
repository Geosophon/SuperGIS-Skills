# iClient-JavaScript/examples/maplibregl/control_drawControl_4326.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/maplibregl/control_drawControl_4326.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入
* mapbox-gl-draw (https://github.com/mapbox/mapbox-gl-draw)
* maplibre-gl-enhance (https://iclient.supermap.io/web/libs/maplibre-gl-js-enhance/5.9.0-1/maplibre-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
        <title data-i18n="resources.title_drawControlWGS84"></title>
        <script type="text/javascript" src="../js/include-web.js"></script>
        <script
            type="text/javascript"
            include="maplibre-gl-enhance,draw"
            src="../../dist/maplibregl/include-maplibregl.js"
        ></script>
        <style>
            body {
                margin: 0;
                padding: 0;
            }

            #map {
                position: absolute;
                top: 0;
                bottom: 0;
                width: 100%;
            }
        </style>
    </head>

    <body>
        <div id="map"></div>
        <script type="text/javascript">
            MapboxDraw.constants.classes.CONTROL_BASE  = 'maplibregl-ctrl';
            MapboxDraw.constants.classes.CONTROL_PREFIX = 'maplibregl-ctrl-';
            MapboxDraw.constants.classes.CONTROL_GROUP = 'maplibregl-ctrl-group';

            var host = window.isLocal ? window.server : 'https://iserver.supermap.io';
            var count = -1;
            var map = new maplibregl.Map({
                container: 'map',
                style: {
                    version: 8,
                    sources: {
                        'raster-tiles': {
                            type: 'raster',
                            tiles: [host + '/iserver/services/map-world/rest/maps/World'],
                            rasterSource: 'iserver',
                            tileSize: 256
                        }
                    },

                    layers: [
                        {
                            id: 'simple-tiles',
                            type: 'raster',
                            source: 'raster-tiles',
                            minzoom: 0,
                            maxzoom: 22
                        }
                    ]
                },
                crs: maplibregl.CRS.EPSG4326,
                center: [0, 0],
                zoom: 2
            });
            map.on('load', function() {
                draw = new MapboxDraw({
                    displayControlsDefault: false,
                    controls: {
                        polygon: true,
                        trash: true
                    }
                });
                map.addControl(draw, 'top-left');
                map.on('draw.create', getFeature);

                function getFeature(e) {
                    if (map.getLayer('queryDatas')) {
                        map.removeLayer('queryDatas');
                    }
                    if (map.getSource('queryDatas')) {
                        map.removeSource('queryDatas');
                    }

                    var data = draw.getAll();
                    var feature = data.features[data.features.length - 1];
                    var geometryParam = new maplibregl.supermap.GetFeaturesByGeometryParameters({
                        datasetNames: ['World:Countries'],
                        geometry: feature,
                        spatialQueryMode: 'INTERSECT'
                    });
                    new maplibregl.supermap.FeatureService(
                        host + '/iserver/services/data-world/rest/data'
                    ).getFeaturesByGeometry(geometryParam).then(function(serviceResult) {
                        map.addSource('queryDatas', {
                            type: 'geojson',
                            data: serviceResult.result.features
                        });
                        map.addLayer({
                            id: 'queryDatas',
                            type: 'fill',
                            source: 'queryDatas',
                            paint: {
                                'fill-color': 'rgba(255, 251, 240, 0.4)',
                                'fill-outline-color': '#ff0000'
                            }
                        });
                    });
                }
                map.addControl(new maplibregl.NavigationControl(), 'top-left');
            });
        </script>
    </body>
</html>
```
