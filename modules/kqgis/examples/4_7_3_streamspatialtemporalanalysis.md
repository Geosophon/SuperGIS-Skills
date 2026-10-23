# 4_7_3_streamspatialtemporalanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_7_3_streamspatialtemporalanalysis.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <script>
            window.lib_path = '../libs/kqwebclient/leaflet/3rd_libs';
        </script>
        <script type="text/javascript" include="leaflet.easybutton,fontawesome,motion" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
        <script src="../js/kqcloud.api.js"></script>
        <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
        <link rel="stylesheet" href="../css/demo.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
        <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
        <script src="../js/tools.js"></script>
        <script src="../js/kqcloudlib/stomp.js"></script>
        <link rel="stylesheet" href="../css/loading.css" />
        <style>
            .attr {
                padding: 6px 8px;
                font: 14px/16px Arial, Helvetica, sans-serif;
                color: white;
                opacity: 0.8;
                background-color: #0c0c0c;
                box-shadow: 2px 2px 2px #888888;
                border-radius: 5px;
                width: 300px;
            }

            #maptools {
                display: flex;
                flex-direction: column;
            }

            #maptools div {
                height: 70px;
                width: 300px;
                display: flex;
                flex-direction: column;
                justify-content: space-around;
                align-items: center;
            }

            #maptools div > span:nth-of-type(1) {
                width: 100%;
                padding: 10px;
            }

            #maptools div > span:nth-of-type(2) {
                width: 100%;
            }

            #maptools input {
                padding-left: 2px;
                color: white;
                background-color: #0c0c0c;
                border-radius: 4px;
                border: 1px solid white;
                width: 294px;
                height: 30px;
                line-height: 30px;
            }

            #act {
                margin: 10px 0;
            }

            .k-notification-info {
                background-color: rgba(0, 0, 0, 0.5);
                border: none;
                padding: 8px 12px;
            }
        </style>
    </head>

    <body onload="onload()">
        <div id="map"></div>
        <div id="notification"></div>
        <div id="loading" style="display: none">
            <div class="loading-container">
                <p class="loadingText">Loading</p>
            </div>
        </div>

        <script type="text/javascript">
            function onload() {
                var icon = L.icon({
                    iconUrl: '../images/car.png',
                    iconAnchor: [14, 16],
                    iconSize: [30, 27]
                });

                // 初始化地图
                var map = L.map('map', {
                    center: [30.6888, 104.1058],
                    zoom: 14,
                    zoomControl: false,
                    crs: L.CRS.TianDiTu_WGS84CRS
                });

                var layergroup = L.layerGroup().addTo(map);

                // 添加天地图中文矢量注记
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'vec', isDegree: true }).addTo(layergroup);
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'cva', isDegree: true }).addTo(layergroup);

                L.rectangle(
                    [
                        [30.680917614940476, 104.08562968771028],
                        [30.700487011913133, 104.12356685201693]
                    ],
                    { color: 'red', fillOpacity: 0 }
                ).addTo(map);

                L.Control.AttributeQuery = L.Control.extend({
                    onAdd: function (map) {
                        var control_html = L.DomUtil.create('div', 'attr');
                        var template = `<div id="maptools">
                            <div>
                                <span>实时流服务</span>                               
                                <input type="text" value="滴滴小车" readonly>
                            </div>                          
                            <div id="att">
                                <span>属性条件（业务表主键属性值）</span>                               
                                <input type="text" value="e9f8835a1e547f7243e6de3f2203b90f" readonly>
                            </div>
                            <div id="spa">
                                <span>空间条件（需转换成wkt格式）</span>                               
                                <input type="text" value="POLYGON((104.08562968771028 30.680917614940476,104.12356685201693 30.680917614940476,104.12356685201693 30.700487011913133,104.08562968771028 30.700487011913133,104.08562968771028 30.680917614940476))" readonly>
                            </div>
                            <div>
                                <span>时间条件</span>                               
                                <input  type="text" value="2016-11-2 00:00:00——2016-11-4 00:00:00" readonly>
                            </div>                           
                            <button id="act">分析</button>
                        </div>
                        `;

                        setTimeout(function () {
                            $('.attr').append(template);
                        });

                        return control_html;
                    }
                });
                L.control.attributeQuery = function (opts) {
                    return new L.Control.AttributeQuery(opts);
                };
                L.control.attributeQuery({ position: 'topleft' }).addTo(map);

                var num = 0;
                var resultLayer = null;
                setTimeout(function () {
                    // 初始化kendo容器

                    $('#act')
                        .kendoButton({
                            click: function () {
                                $('#loading').css('display', 'block');

                                if (resultLayer) {
                                    resultLayer.remove();
                                }
                                let params = {
                                    begin: '2016-11-02 00:00:00',
                                    end: '2016-11-03 00:00:00',
                                    geom: JSON.stringify({
                                        type: 'Polygon',
                                        coordinates: [
                                            [
                                                [104.0856296877, 30.6809176149],
                                                [104.0856296877, 30.7004870119],
                                                [104.123566852, 30.7004870119],
                                                [104.123566852, 30.6809176149],
                                                [104.0856296877, 30.6809176149]
                                            ]
                                        ]
                                    }),
                                    streamid: kqcloud.streamId,
                                    oid: 'e9f8835a1e547f7243e6de3f2203b90f'
                                };
                                kqcloud.streamspacetime(params).done(function (data) {
                                    $('#loading').css('display', 'none');

                                    let route = [];
                                    for (let key of Object.keys(data.content[0].trackmap)) {
                                        const coorObj = JSON.parse(data.content[0].trackmap[key]);
                                        route.push([Number(coorObj.lat), Number(coorObj.lon)]);
                                    }
                                    //结果展示
                                    resultLayer = L.motion
                                        .polyline(
                                            route,
                                            {
                                                color: '#3388ff'
                                            },
                                            {
                                                auto: true,
                                                duration: 15000
                                            },
                                            {
                                                showMarker: true
                                            }
                                        )
                                        .addTo(map);
                                });
                            }
                        })
                        .data('kendoButton');

                    var notification = $('#notification')
                        .kendoNotification({
                            position: {
                                pinned: true,
                                bottom: 12,
                                right: 12
                            },
                            autoHideAfter: 2000,
                            stacking: 'up',
                            templates: [
                                {
                                    type: 'info',
                                    template: `<div>#= message #</div>`
                                }
                            ]
                        })
                        .data('kendoNotification');
                    L.DomEvent.disableScrollPropagation($('#maptools')[0]).disableClickPropagation($('#maptools')[0]);
                });
            }
        </script>
    </body>
</html>
```

