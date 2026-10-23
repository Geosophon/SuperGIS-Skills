# 1_2_4_identify

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_2_4_identify.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <script>
            window.lib_path = '../libs/kqwebclient/leaflet/3rd_libs';
        </script>
        <script type="text/javascript" include="leaflet.easybutton,fontawesome" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
        <script src="../js/kqcloud.api.js"></script>
        <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
        <link rel="stylesheet" href="../css/demo.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
        <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
        <script src="../js/formatJson.js"></script>
        <link rel="stylesheet" href="../css/loading.css" />
        <style>
            #maptools {
                padding: 6px 8px;
                font: 14px/16px Arial, Helvetica, sans-serif;
                color: white;
                opacity: 0.8;
                background-color: #0c0c0c;
                box-shadow: 2px 2px 2px #888888;
                border-radius: 5px;
                width: 300px;
                height: 235px;
                margin: 8px 7px;
                position: absolute;
                left: 0px;
                top: 0px;
                z-index: 99999;
            }

            #maptools div:nth-of-type(1) {
                height: 70px;
                width: 300px;
                display: flex;
                flex-direction: column;
                justify-content: space-around;
                align-items: center;
            }

            #maptools div:nth-of-type(1) > span:nth-of-type(1) {
                width: 100%;
                padding: 10px;
            }

            #maptools div:nth-of-type(1) > span:nth-of-type(2) {
                width: 100%;
            }

            #maptools div:nth-of-type(2) {
                height: 150px;
                width: 300px;
                display: flex;
                flex-direction: column;
                justify-content: space-around;
                align-items: center;
            }

            #maptools div:nth-of-type(2) > span:nth-of-type(1) {
                width: 100%;
                padding: 10px;
            }

            #result {
                width: 100%;
                height: 150px;
            }

            #result::-webkit-scrollbar {
                width: 5px;
            }

            #result::-webkit-scrollbar-track {
                display: none;
            }

            #result::-webkit-scrollbar-thumb {
                background-color: grey;
                border-radius: 2px;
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
        <div id="maptools">
            <div>
                <span>图层</span>
                <input id="layer" type="text" />
            </div>
            <div>
                <span>查询结果</span>
                <textarea id="result" class="k-textbox"></textarea>
            </div>
        </div>
        <div id="loading" style="display: none">
            <div class="loading-container">
                <p class="loadingText">Loading</p>
            </div>
        </div>
        <script type="text/javascript">
            function onload() {
                // 初始化kendo容器
                $('#layer')
                    .kendoDropDownList({
                        dataSource: [
                            { text: '全国路网', value: kqcloud.roads },
                            { text: '建筑物', value: kqcloud.buldings }
                        ],
                        dataTextField: 'text',
                        dataValueField: 'value',
                        index: 1,
                        change: onChange
                    })
                    .data('kendoDropDownList');

                function onChange() {
                    const value = $('#layer').val();
                    $('#result').val('');
                    if (value === kqcloud.roads) {
                        buildingsLayer.remove();
                        roadLayer.addTo(map);
                    } else if (value === kqcloud.buldings) {
                        roadLayer.remove();
                        buildingsLayer.addTo(map);
                    }
                }

                // 初始化地图
                var map = L.map('map', {
                    center: [34.26828246182957, 108.94068717956544],
                    zoom: 15,
                    zoomControl: false,
                    crs: L.CRS.TianDiTu_WGS84CRS
                });
                layergroup = L.layerGroup();
                layergroup.addTo(map);
                // 添加天地图中文矢量注记
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'vec', isDegree: true }).addTo(layergroup);
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'cva', isDegree: true }).addTo(layergroup);

                var wmsUrl = kqcloud.kqcloud_ip + '/kqcloudserver/wms';
                // 添加wms图层  路网
                roadLayer = L.kqmap.mapping.wmsLayer(wmsUrl, {
                    layers: kqcloud.roads,
                    styles: 'L-线-公路线-简约风',
                    version: '1.1.0'
                });
                // 添加wms图层  建筑物
                buildingsLayer = L.kqmap.mapping.wmsLayer(wmsUrl, {
                    layers: kqcloud.buldings,
                    styles: 'M-面-太阳黄',
                    version: '1.1.0'
                });

                // 监听点击事件
                map.on('click', function (e) {
                    const latlng = e.latlng;
                    const point = `POINT(${latlng.lng} ${latlng.lat})`;
                    $('#loading').css('display', 'block');
                    query(point);
                });

                // 要素识别
                function query(point) {
                    const layerId = $('#layer').val().split(':')[1];
                    const params = {
                        geom: point,
                        layerIds: layerId
                    };
                    kqcloud
                        .identify(params)
                        .done(function (data) {
                            $('#loading').css('display', 'none');
                            $('#result').val(formatJson(data));
                            notification.show(
                                {
                                    message: '要素点选查询成功！'
                                },
                                'info'
                            );
                        })
                        .fail(function (err) {
                            $('#loading').css('display', 'none');
                            notification.show(
                                {
                                    message: '要素点选查询失败！'
                                },
                                'info'
                            );
                        });
                }

                onChange();
                function a() {
                    const postData = {
                        datasetName: '省_1',
                        datasourceName: 'bhData',
                        filter: "{where: 'KID=2'}",
                        asyn: false,
                        returnContent: false,
                        hasGeometry: true
                    };
                    $.ajax({
                        type: 'put',
                        url: 'http://172.4.2.34:8699/kqgis/rest/services/data/data/featurequery',
                        data: postData,
                        dataType: 'json',
                        success: function (data) {
                            console.log(data);
                        }
                    });
                }
                a();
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
            }
        </script>
    </body>
</html>
```

