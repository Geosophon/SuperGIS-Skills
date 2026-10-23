# 4_7_1_streamsubscribe

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_7_1_streamsubscribe.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <script>
            window.lib_path = '../libs/kqwebclient/leaflet/3rd_libs';
        </script>
        <script type="text/javascript" include="leaflet.easybutton,fontawesome,rotatedmarker,canvas-markers" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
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
                var value; //过滤类型
                var spatialLayer; //空间过滤范围图层
                var stompClient; //stomp对象
                var subscribe; //监听对象
                var carList = []; //小车合集
                var icon = L.icon({
                    iconUrl: '../images/car.png',
                    iconAnchor: [14, 16],
                    iconSize: [30, 27]
                });

                function onChange() {
                    value = $('#filter').val();
                    if (value === 'att') {
                        $('#att').css('display', 'flex');
                        $('#spa').css('display', 'none');
                        if (spatialLayer) {
                            spatialLayer.remove();
                        }
                    } else if (value === 'spa') {
                        $('#att').css('display', 'none');
                        $('#spa').css('display', 'flex');
                        spatialLayer = L.rectangle(
                            [
                                [30.680917614940476, 104.06562968771028],
                                [30.700487011913133, 104.10356685201693]
                            ],
                            { color: 'red', fillOpacity: 0 }
                        ).addTo(map);
                    } else {
                        $('#att').css('display', 'none');
                        $('#spa').css('display', 'none');
                        if (spatialLayer) {
                            spatialLayer.remove();
                        }
                    }
                    //清楚订阅对象、图层
                    if (stompClient) {
                        subscribe.unsubscribe();
                        subscribe = null;
                        carLayer.clearLayers();
                        stompClient.disconnect(() => {
                            console.log('WebSocket连接关闭。');
                        });
                        stompClient = null;
                        carList = [];
                    }
                }
                // 初始化地图
                var map = L.map('map', {
                    center: [30.6888, 104.0858],
                    zoom: 14,
                    zoomControl: false,
                    crs: L.CRS.TianDiTu_WGS84CRS
                });

                var layergroup = L.layerGroup().addTo(map);
                var carLayer = L.featureGroup().addTo(map); //小车图层

                // 添加天地图中文矢量注记
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'vec', isDegree: true }).addTo(layergroup);
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'cva', isDegree: true }).addTo(layergroup);

                L.Control.AttributeQuery = L.Control.extend({
                    onAdd: function (map) {
                        var control_html = L.DomUtil.create('div', 'attr');
                        var template = `<div id="maptools">
                            <div>
                                <span>实时流服务</span>                               
                                <input type="text" value="滴滴小车" readonly>
                            </div>
                            <div>
                                <span>过滤条件</span>                               
                                <input id="filter" type="text" >
                            </div>
                            <div id="att">
                                <span>属性条件</span>                               
                                <input type="text" value="'carid' == 'e9f8835a1e547f7243e6de3f2203b90f'" readonly>
                            </div>
                            <div id="spa">
                                <span>空间条件（需转换成wkt格式）</span>                               
                                <input type="text" value="POLYGON((104.06562968771028 30.680917614940476,104.10356685201693 30.680917614940476,104.10356685201693 30.700487011913133,104.06562968771028 30.700487011913133,104.06562968771028 30.680917614940476))" readonly>
                            </div>                           
                            <button id="act">订阅实时流</button>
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
                setTimeout(function () {
                    // 初始化kendo容器
                    $('#filter')
                        .kendoDropDownList({
                            dataSource: [
                                { text: '不过滤', value: 'all' },
                                { text: '属性过滤', value: 'att' },
                                { text: '空间过滤', value: 'spa' }
                            ],
                            dataTextField: 'text',
                            dataValueField: 'value',
                            index: 0,
                            change: onChange
                        })
                        .data('kendoDropDownList');

                    $('#act')
                        .kendoButton({
                            click: function () {
                                const header = {}; //属性过滤
                                const selectorHeader = {}; //空间过滤
                                if (value === 'att') {
                                    selectorHeader.selector = `#root.headers['nativeHeaders']['carid'][0]=='e9f8835a1e547f7243e6de3f2203b90f'`;
                                } else if (value === 'spa') {
                                    header.scope =
                                        'POLYGON((104.06562968771028 30.680917614940476,104.10356685201693 30.680917614940476,104.10356685201693 30.700487011913133,104.06562968771028 30.700487011913133,104.06562968771028 30.680917614940476))';
                                    header.relation = 'within';
                                }

                                // 获取STOMP子协议的客户端对象
                                stompClient = Stomp.client(`ws://${kqcloud.kqcloud_ip.split('//')[1]}/streaming/ws`);
                                // 拦截输出的一大堆垃圾信息
                                stompClient.debug = null;

                                stompClient.connect(header, function (frame) {
                                    console.log('WebSocket连接打开。');

                                    subscribe = stompClient.subscribe(
                                        `/stream/${kqcloud.streamId}`,
                                        function (message) {
                                            let data = JSON.parse(message.body);

                                            const index = carList.findIndex(function (item) {
                                                //小车是否存在
                                                return item.carid === data.carid;
                                            });

                                            if (index === -1) {
                                                //新增小车
                                                // 创建小车
                                                let marker = L.marker([parseFloat(data.latitude), parseFloat(data.longitude)], { icon: icon });
                                                // 添加小车
                                                carLayer.addLayer(marker);

                                                carList.push({ obj: marker, carid: data.carid, longitude: data.longitude, latitude: data.latitude });
                                            } else {
                                                //小车存在改变位置
                                                let rotation = calculateRotation(
                                                    parseFloat(data.longitude) - parseFloat(carList[index].longitude),
                                                    parseFloat(data.latitude) - parseFloat(carList[index].latitude)
                                                );

                                                carList[index].obj.setRotationAngle(rotation);
                                                carList[index].obj.setLatLng([parseFloat(data.latitude), parseFloat(data.longitude)]);
                                                carList[index].longitude = data.longitude;
                                                carList[index].latitude = data.latitude;
                                            }
                                        },
                                        selectorHeader
                                    );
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

                    onChange();
                    L.DomEvent.disableScrollPropagation($('#maptools')[0]).disableClickPropagation($('#maptools')[0]);
                });
            }
        </script>
    </body>
</html>
```

