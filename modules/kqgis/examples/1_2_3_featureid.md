# 1_2_3_featureid

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_2_3_featureid.html`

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
        <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
        <link rel="stylesheet" href="../css/demo.css" />

        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
        <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>

        <style>
            #maptools {
                margin: 8px 7px;
                position: absolute;
                left: 0px;
                top: 0px;
                font-size: 12px;
                z-index: 99999;
            }

            #maptools #pane {
                font: 14px/16px Arial, Helvetica, sans-serif;
                color: white;
                opacity: 0.8;
                border-radius: 4px;
                background-color: #0c0c0c;
                box-shadow: 2px 2px 2px #888888;
                padding: 10px;
            }

            #maptools .k-dropdown {
                width: 170px;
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
            <div id="pane">
                <span>featureid：</span>
                <input id="selector" />
            </div>
        </div>
    </body>
    <script type="text/javascript">
        function onload() {
            function changeFeatureid(value) {
                wmsLayer.setParams({ featureid: value });
                notification.show(
                    {
                        message: '更改featureid！'
                    },
                    'info'
                );
            }

            function onChange() {
                var value = $('#selector').val();

                changeFeatureid(value);
            }

            var data = [
                { text: '不使用featureid', value: null },
                { text: 'featureid=862961', value: '862961' },
                { text: 'featureid=41025', value: '41025' },
                { text: 'featureid=41612', value: '41612' }
            ];

            $('#selector').kendoDropDownList({
                dataTextField: 'text',
                dataValueField: 'value',
                dataSource: data,
                index: 0,
                change: onChange
            });

            // 初始化地图
            map = L.map('map', {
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

            var chinaUrl = kqcloud.kqcloud_ip + '/kqcloudserver/wms';
            var wmsLayer = L.kqmap.mapping
                .wmsLayer(chinaUrl, {
                    layers: kqcloud.buldings,
                    version: '1.1.0',
                    styles: 'M-面-太阳黄'
                })
                .addTo(map);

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
</html>
```

