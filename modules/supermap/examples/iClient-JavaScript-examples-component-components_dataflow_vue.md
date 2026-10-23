# iClient-JavaScript/examples/component/components_dataflow_vue.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/component/components_dataflow_vue.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入 
* vue-iclient (https://github.com/SuperMap/vue-iclient)
* mapbox-gl-enhance (https://iclient.supermap.io/web/libs/mapbox-gl-js-enhance/1.12.1-10/mapbox-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title data-i18n="resources.title_componentsDataFlow_Vue"></title>
        <script type="text/javascript" include="vue" src="../js/include-web.js"></script>
        <script
            include="iclient-mapboxgl-vue,mapbox-gl-enhance"
            src="../../dist/mapboxgl/include-mapboxgl.js"
        ></script>
        <style>
            #main {
                margin: 0 auto;
                width: 100%;
                height: 100%;
            }
        </style>
    </head>

    <body style=" margin: 0;overflow: hidden;background: #fff;width: 100%;height:100%;position: absolute;top: 0;">
        <div id="main">
            <sm-web-map :map-options="mapOptions">
                <sm-data-flow-layer
                    :service-url="dataFlowUrl"
                    :layer-style="layerStyle"
                ></sm-data-flow-layer>
            </sm-web-map>
        </div>
        <script>
            var host = window.isLocal ? window.server : "https://iserver.supermap.io";
            var attribution =
                "<a href='https://www.mapbox.com/about/maps/' target='_blank'>© Mapbox </a>" +
                " with <span>© <a href='https://iclient.supermap.io' target='_blank'>SuperMap iClient</a> | </span>" +
                " Map Data <span>© <a href='http://support.supermap.com.cn/product/iServer.aspx' target='_blank'>SuperMap iServer</a></span> ";
            SuperMap.SecurityManager.registerToken(
                "wss://iclsvrws.supermap.io/iserver/services/dataflowTest/dataflow",
                window.exampleToken
            );
            // 模拟 dataflow 实时数据
            var featureResult, dataFlowBroadcast, timer;
            function broadcast() {
                var features = [];
                for (var index = 0; index < featureResult.length; index++) {
                    var count = parseInt(Math.random() * featureResult.length);
                    var geometry = featureResult[count].geometry;
                    var feature = {
                        geometry: geometry,
                        type: "Feature",
                        properties: { id: index + 1, time: new Date() }
                    };
                    features.push(feature);
                }
                dataFlowBroadcast.broadcast(features);
            }

            function query() {
                var param = new SuperMap.QueryBySQLParameters({
                    queryParams: { name: "Capitals@World#3", attributeFilter: "SMID > 0" }
                });
                var queryService = new mapboxgl.supermap.QueryService(
                    host + "/iserver/services/map-world/rest/maps/World"
                ).queryBySQL(param, function(serviceResult) {
                    featureResult = serviceResult.result && serviceResult.result.recordsets[0].features.features;
                    dataFlowBroadcast = new mapboxgl.supermap.DataFlowService(
                        "wss://iclsvrws.supermap.io/iserver/services/dataflowTest/dataflow"
                    ).initBroadcast();
                    dataFlowBroadcast.on("broadcastSocketConnected", function(e) {
                        timer = window.setInterval(broadcast, 2000);
                    });
                });
            }
            query();

            new Vue({
                el: "#main",
                data() {
                    return {
                        dataFlowUrl: "wss://iclsvrws.supermap.io/iserver/services/dataflowTest/dataflow",
                        layerStyle: {
                            circle: new SuperMap.Components.commontypes.CircleStyle({
                                "circle-color": "#3fb1e3",
                                "circle-radius": 6
                            })
                        },
                        mapOptions: {
                            container: "map",
                            style: {
                                version: 8,
                                sources: {
                                    "raster-tiles": {
                                        attribution: attribution,
                                        type: "raster",
                                        tiles: [
                                            host +
                                                "/iserver/services/map-china400/rest/maps/China/zxyTileImage.png?z={z}&x={x}&y={y}"
                                        ],
                                        tileSize: 256
                                    }
                                },
                                layers: [
                                    {
                                        id: "simple-tiles",
                                        type: "raster",
                                        source: "raster-tiles",
                                        minzoom: 0,
                                        maxzoom: 22
                                    }
                                ]
                            },
                            center: [120.143, 30.236],
                            zoom: 2
                        }
                    };
                }
            });
        </script>
    </body>
</html>
```
