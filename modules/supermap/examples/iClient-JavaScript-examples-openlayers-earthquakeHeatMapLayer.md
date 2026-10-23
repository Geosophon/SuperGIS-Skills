# iClient-JavaScript/examples/openlayers/earthquakeHeatMapLayer.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/openlayers/earthquakeHeatMapLayer.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="initial-scale=1.0, user-scalable=no, width=device-width">
    <title data-i18n="resources.title_earthquakeHeatMapLayer"></title>
    <script type="text/javascript" src="../../dist/ol/include-ol.js"></script>
    <style>
        body {
            margin: 0;
            overflow: hidden;
            background: #fff;
            width: 100%;
            height: 100%
        }

        #map {
            position: absolute;
            width: 100%;
            height: 100%;
        }
    </style>
</head>

<body>
    <div id="map"></div>
    <script type="text/javascript" include="jquery,papaparse" src="../js/include-web.js"></script>
    <script type="text/javascript">
        var host = window.isLocal ? window.server : "https://iserver.supermap.io";
        var url = host + "/iserver/services/map-world/rest/maps/World";
        var map;
        map = new ol.Map({
            target: 'map',
            // ol v7版本用法为ol.control.defaults.defaults； v6版本以下用法为ol.control.defaults
            controls: ol.control.defaults.defaults({ attributionOptions: { collapsible: false } }),
            view: new ol.View({
                center: [0, 0],
                zoom: 2,
                projection: 'EPSG:4326',
                multiWorld: true
            })
        });
        var iserverWorldLayer = new ol.layer.Tile({
            source: new ol.source.TileSuperMapRest({
                url: url,
                wrapX: true
            }),
            projection: 'EPSG:4326'
        });
        map.addLayer(iserverWorldLayer);


        //加载热力图
        var radius = 15, heatFeatures = [], heatMapSource, heatMapLayer;
        $.get('../data/chinaEarthquake.csv', function (csvstr) {
            var data = Papa.parse(csvstr, { skipEmptyLines: true, header: true }).data;
            for (var i = 0; i < data.length; i++) {
                if (data[i].Y <= 85) {
                    heatFeatures.push(new ol.Feature({
                        geometry: new ol.geom.Point([data[i].X, data[i].Y]),
                        Properties: { "value": data[i].level / 50 }
                    }))
                }
            };
            heatMapSource = new ol.source.HeatMap("heatMap", {
                "map": map,
                "id": "heatmap",
                "radius": radius,
                //权重
                "featureWeight": "value",
            });
            heatMapSource.addFeatures(heatFeatures);
            heatMapLayer = new ol.layer.Image({
                source: heatMapSource
            });
            map.addLayer(heatMapLayer);
        });


    </script>
</body>

</html>
```
