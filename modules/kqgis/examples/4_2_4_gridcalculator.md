# 4_2_4_gridcalculator

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_2_4_gridcalculator.html`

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
                display: flex;
                flex-direction: column;
                padding: 6px 8px;
                font: 14px/16px Arial, Helvetica, sans-serif;
                color: white;
                opacity: 0.8;
                background-color: #0c0c0c;
                box-shadow: 2px 2px 2px #888888;
                border-radius: 5px;
                margin: 8px 7px;
                width: 300px;
                height: 330px;
                z-index: 9999;
                position: absolute;
            }

            #maptools div:nth-of-type(1),
            #maptools div:nth-of-type(2),
            #maptools div:nth-of-type(3),
            #maptools div:nth-of-type(4) {
                height: 70px;
                width: 300px;
                display: flex;
                flex-direction: column;
                justify-content: space-around;
                align-items: center;
            }

            #maptools div:nth-of-type(1) > span:nth-of-type(1),
            #maptools div:nth-of-type(2) > span:nth-of-type(1),
            #maptools div:nth-of-type(3) > span:nth-of-type(1),
            #maptools div:nth-of-type(4) > span:nth-of-type(1) {
                width: 100%;
                padding: 10px;
            }

            #maptools input {
                padding-left: 2px;
                color: white;
                background-color: #0c0c0c;
                border-radius: 4px;
                border: 1px solid white;
                width: 300px;
                height: 30px;
                line-height: 30px;
            }

            #maptools .k-dropdown {
                width: 300px;
            }

            #query {
                margin: 10px 0;
                border-color: #5f5f5f;
                background-color: #5f5f5f;
                padding: 7px 0px;
                color: #c9c9c8;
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
        <div id="maptools">
            <div>
                <span>图层</span>
                <input type="text" value="青海高光谱" readonly />
            </div>
            <div>
                <span>分析类型</span>
                <input id="types" />
            </div>
            <div>
                <span>计算公式</span>
                <input id="formula" readonly />
            </div>
            <div>
                <span>波段</span>
                <input id="bands" readonly />
            </div>
            <button id="query">计算</button>
        </div>
        <div id="notification"></div>
        <div id="loading" style="display: none">
            <div class="loading-container">
                <p class="loadingText">Loading</p>
            </div>
        </div>

        <script type="text/javascript">
            function onload() {
                var resultLayer;
                var types = [
                    { text: 'DO溶解氧浓度', value: `DO溶解氧浓度` },
                    { text: 'COD化学需氧量', value: 'COD化学需氧量' },
                    { text: 'DOB生化需氧量', value: `DOB生化需氧量` },
                    { text: 'SSS海表盐度', value: `SSS海表盐度` }
                ];

                var data = [
                    { name: 'DO溶解氧浓度', format: '22.204*Math.pow((a+b),2)-72.275*(a+b)+63.972', bands: [8, 9], style: 'R-溶解氧浓度' },
                    { name: 'COD化学需氧量', format: '70.467*( a/b)^2-94.034*( a/b) +36.319', bands: [12, 14], style: 'R-化学需氧量' },
                    { name: 'DOB生化需氧量', format: '-5.1777*(a/b)^2+48.635*(a/b)-36.152', bands: [13, 14], style: 'R-生化需氧量' },
                    { name: 'SSS海表盐度', format: '-27.06*(a/b)+54.52', bands: [5, 13], style: 'R-海表盐度' }
                ];

                $('#types').kendoDropDownList({
                    dataTextField: 'text',
                    dataValueField: 'value',
                    dataSource: types,
                    index: 0,
                    change: onChange
                });
                // 初始化地图
                var map = L.map('map', {
                    center: [36.942448925461724, 99.70516977555668],
                    zoom: 12,
                    zoomControl: false,
                    crs: L.CRS.TianDiTu_WGS84CRS
                });
                layergroup = L.layerGroup();
                layergroup.addTo(map);
                // 添加天地图中文矢量注记
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'vec', isDegree: true }).addTo(layergroup);
                L.kqmap.mapping.tiandituTileLayer({ layerType: 'cva', isDegree: true }).addTo(layergroup);

                var wmsUrl = kqcloud.kqcloud_ip + '/kqcloudserver/wms';
                // 添加wms图层  青海高光谱
                L.kqmap.mapping
                    .wmsLayer(wmsUrl, {
                        layers: kqcloud.ex_inversion,
                        styles: 'R-高光谱',
                        version: '1.1.0'
                    })
                    .addTo(map);

                function onChange(e) {
                    if (resultLayer) {
                        resultLayer.removeFrom(map);
                        resultLayer = null;
                    }
                    const val = $('#types').val();
                    const obj = data.find(function (obj) {
                        return obj.name === val;
                    });
                    $('#formula').val(obj.format);
                    $('#bands').val(obj.bands.toString());
                }
                onChange();

                // 初始化kendo容器
                $('#query')
                    .kendoButton({
                        click: function () {
                            const val = $('#types').val();
                            const obj = data.find(function (obj) {
                                return obj.name === val;
                            });
                            const layerId = kqcloud.ex_inversion.split(':')[1];
                            $('#loading').css('display', 'block');
                            var params = {
                                customVariable: 'a,b', //变量,对用公式中的变量，也与波段一一对应
                                bands: obj.bands, // 参数内波段数与选中的真实波段数相差1，比如选中的是9波段，该参数内出现的就是8
                                layerIdList: [layerId, layerId], // 和波段一一对应
                                scriptExpression: obj.format, // 计算公式
                                layerName: '栅格计算器_' + obj.name
                            };
                            kqcloud
                                .rasterCalculator(params)
                                .done(function (data) {
                                    $('#loading').css('display', 'none');

                                    resultLayer = L.kqmap.mapping.wmsLayer(wmsUrl, {
                                        layers: 'kanq:' + data.content,
                                        styles: obj.style,
                                        version: '1.1.0'
                                    });
                                    resultLayer.addTo(map); //显示结果图层
                                    notification.show(
                                        {
                                            message: '分析成功！'
                                        },
                                        'info'
                                    );
                                })
                                .fail(function (err) {
                                    $('#loading').css('display', 'none');
                                    console.log(error);
                                    notification.show(
                                        {
                                            message: '分析失败！'
                                        },
                                        'info'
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

                L.DomEvent.disableScrollPropagation($('#maptools')[0]).disableClickPropagation($('#maptools')[0]);
            }
        </script>
    </body>
</html>
```

