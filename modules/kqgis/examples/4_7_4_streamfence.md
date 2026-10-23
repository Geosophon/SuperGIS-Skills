# 4_7_4_streamfence

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_7_4_streamfence.html`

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
        <script src="../js/terraformer.js"></script>
        <script src="../js/terraformer-wkt-parser.min.js"></script>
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
                var stompClient; //stomp对象
                var subscribe; //监听对象
                var carList = []; //小车合集
                var spatialLayer; //围栏图层
                var icon = L.icon({
                    iconUrl: '../images/car.png',
                    iconAnchor: [14, 16],
                    iconSize: [30, 27]
                });
                var insideIcon = L.icon({
                    iconUrl: '../images/car_inside.png',
                    iconAnchor: [14, 16],
                    iconSize: [30, 27]
                });

                var params = {
                    streamid: kqcloud.fenceId
                };
                // 初始化地图
                var map = L.map('map', {
                    center: [30.6838, 104.0788],
                    zoom: 16,
                    zoomControl: false,
                    crs: L.CRS.TianDiTu_WGS84CRS
                });

                var layergroup = L.layerGroup().addTo(map);
                var carLayer = L.featureGroup().addTo(map); //小车图层

                // 添加天地图中文矢量注记
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'vec', isDegree: true }).addTo(layergroup);
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'cva', isDegree: true }).addTo(layergroup);

                var inside = { color: 'red', dashArray: '8,5', fillOpacity: 0, weight: 2 };
                var outside = { color: '#3388ff', dashArray: '8,5', fillOpacity: 0, weight: 2 };

                function style(feature) {
                    return outside;
                }

                function onEachFeature(feature, layer) {
                    fenceList.push({ fenceid: feature.fenceid, fence: layer });
                }

                var fenceList = [];
                kqcloud.getSchemaTableData(params).done(function (data) {
                    let fenceJson = JSON.parse(data.content.data[0].fence);

                    fenceJson.fenceid = data.content.data[0].objectid;
                    //加载围栏图层
                    spatialLayer = L.geoJson(fenceJson, {
                        style: style,
                        onEachFeature: onEachFeature
                    }).addTo(map);
                });

                L.Control.AttributeQuery = L.Control.extend({
                    onAdd: function (map) {
                        var control_html = L.DomUtil.create('div', 'attr');
                        var template = `<div id="maptools">
                            <div>
                                <span>围栏服务</span>                               
                                <input type="text" value="滴滴小车" readonly>
                            </div>                           
                            <div id="spa">
                                <span>围栏（需转换成wkt格式）</span>                               
                                <input type="text" value="POLYGON((104.07284335167996 30.68050005037539,104.08661917718045 30.68050005037539,104.08661917718045 30.686679859945702,104.07284335167996 30.686679859945702,104.07284335167996 30.68050005037539))" readonly>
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
                    $('#act')
                        .kendoButton({
                            click: function () {
                                carList = [];
                                // 获取STOMP子协议的客户端对象
                                stompClient = Stomp.client(`ws://${kqcloud.kqcloud_ip.split('//')[1]}/streaming/ws`);
                                // 拦截输出的一大堆垃圾信息
                                stompClient.debug = null;

                                stompClient.connect({}, function (frame) {
                                    console.log('WebSocket连接打开。');

                                    subscribe = stompClient.subscribe(`/stream/${kqcloud.fenceId}`, function (message) {
                                        let data = JSON.parse(message.body);

                                        const index = carList.findIndex(function (item) {
                                            //小车是否存在
                                            return item.carid === data.id;
                                        });

                                        let timestamp = new Date(dateFormat(data.time)).getTime();

                                        if (index === -1) {
                                            //添加小车
                                            // 创建小车
                                            let marker = L.marker([parseFloat(data.object.coordinates[1]), parseFloat(data.object.coordinates[0])], {
                                                icon: data.detect === 'inside' ? insideIcon : icon
                                            });
                                            // 添加小车
                                            carLayer.addLayer(marker);

                                            carList.push({
                                                obj: marker,
                                                carid: data.id,
                                                longitude: data.object.coordinates[0],
                                                latitude: data.object.coordinates[1],
                                                fence: [{ id: data.hook, spatialRel: data.detect }],
                                                time: timestamp
                                            });
                                        } else {
                                            // 更新围栏信息
                                            const fenceIndex = carList[index].fence.findIndex(function (item) {
                                                return item.id === data.hook;
                                            });
                                            if (fenceIndex === -1) {
                                                carList[index].fence.push({ id: data.hook, spatialRel: data.detect });
                                            } else {
                                                carList[index].fence[fenceIndex].spatialRel = data.detect;
                                            }

                                            if (timestamp > carList[index].time) {
                                                // 更新小车坐标
                                                let rotation = calculateRotation(
                                                    parseFloat(data.object.coordinates[0]) - parseFloat(carList[index].longitude),
                                                    parseFloat(data.object.coordinates[1]) - parseFloat(carList[index].latitude)
                                                );

                                                carList[index].obj.setRotationAngle(rotation);
                                                carList[index].obj.setLatLng([parseFloat(data.object.coordinates[1]), parseFloat(data.object.coordinates[0])]);
                                                carList[index].longitude = data.object.coordinates[0];
                                                carList[index].latitude = data.object.coordinates[1];
                                                carList[index].time = timestamp;
                                            }

                                            const fenceObj = fenceList.find(function (item) {
                                                return item.fenceid === data.hook;
                                            });
                                            const spatialRel = carList.some(function (feature) {
                                                return feature.fence.some(function (fence) {
                                                    return fence.spatialRel === 'inside' && fence.id === data.hook;
                                                });
                                            });

                                            const isInside = carList[index].fence.some(function (fence) {
                                                return fence.spatialRel === 'inside';
                                            });

                                            if (fenceObj) {
                                                fenceObj.fence.setStyle(spatialRel ? inside : outside); //设置围栏样式
                                                carList[index].obj.setIcon(isInside ? insideIcon : icon); //设置小车样式
                                            }
                                        }
                                    });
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

