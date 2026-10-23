# iClient-JavaScript/examples/leaflet/04_bufferAnalystService_FGB.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/leaflet/04_bufferAnalystService_FGB.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title data-i18n="resources.title_bufferAnalystService_FGB"></title>
    <script type="text/javascript" src="../js/include-web.js"></script>
</head>
<body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
<div id="map" style="margin:0 auto;width: 100%;height: 100%"></div>
<script type="text/javascript" src="../../dist/leaflet/include-leaflet.js"></script>
<script type="text/javascript">
    var host = window.isLocal ? window.server : "https://iserver.supermap.io";
    var map, roadLine, dsBufferAnalystService, dsBufferAnalystParameters, resultLayer,
        baseUrl = host + "/iserver/services/map-changchun/rest/maps/长春市区图",
        serviceUrl = host + "/iserver/services/spatialanalyst-changchun/restjsr/spatialanalyst";
    map = L.map('map', {
        crs: new L.supermap.CRS.NonEarthCRS({
            bounds: L.bounds([48.4, -7668.25], [8958.85, -55.58]),
            origin: L.point(48.4, -55.58)
        }),
        center: [-3375, 5105],
        maxZoom: 18,
        zoom: 6
    });
    new L.supermap.TiledMapLayer(baseUrl, {noWrap: true}).addTo(map).once("load", function () {
        bufferAnalystProcess();
    });

    function bufferAnalystProcess() {
        roadLine = L.polyline([
            [-3337.3849141502124, 4933.319287022352],
            [-3349.3316322355736, 4960.9674060199022],
            [-3358.8890067038628, 5006.0235999418364],
            [-3378.0037556404409, 5075.3145648369318],
            [-3376.9669111768926, 5305.19551436013]
        ]).addTo(map);
        dsBufferAnalystService = new L.supermap.SpatialAnalystService(serviceUrl);
        dsBufferAnalystParameters = new L.supermap.DatasetBufferAnalystParameters({
            dataset: "RoadLine2@Changchun",
            filterQueryParameter: new L.supermap.FilterParameter({
                attributeFilter: "NAME='团结路'"
            }),
            bufferSetting: new L.supermap.BufferSetting({
                endType: L.supermap.BufferEndType.ROUND,
                leftDistance: {value: 10},
                rightDistance: {value: 10},
                semicircleLineSegment: 10
            })
        });
  
        dsBufferAnalystService.bufferAnalysis(dsBufferAnalystParameters, 'FGB').then(function (serviceResult) {
            new L.supermap.FGBLayer(serviceResult.result.newResourceLocation, {
              style: {
                color: 'red'
              },
              strategy: 'all'
            }).addTo(map);
        });

    }
</script>
</body>
</html>
```
