# 4_6_1_dlbm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_6_1_dlbm.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <script>
            window.lib_path = '../libs/kqwebclient/leaflet/3rd_libs';
        </script>
        <script type="text/javascript" include="leaflet.easybutton,fontawesome,turf" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
        <script src="../js/kqcloud.api.js"></script>
        <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
        <link rel="stylesheet" href="../css/demo.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
        <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
        <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
        <script src="../js/terraformer.js"></script>
        <script src="../js/terraformer-wkt-parser.min.js"></script>
        <style>
            #maptools {
                margin: 10px;
                padding: 10px;
                position: absolute;
                left: 0px;
                top: 0px;
                font-size: 12px;
                z-index: 99999;
                font: 14px/16px Arial, Helvetica, sans-serif;
                color: white;
                opacity: 0.8;
                background-color: #0c0c0c;
                border-radius: 4px;
                width: 300px;
            }

            .labeltxt {
                width: 50px;
                display: inline-block;
                text-align: right;
                margin-right: 5px;
            }

            input {
                background-color: #5f5f5f;
                color: #fff;
                height: 26px;
                width: 230px;
                text-indent: 5px;
                border: none;
                outline: none;
            }

            .divStyle {
                margin-top: 10px;
            }

            #search {
                background-color: #5f5f5f;
                color: #fff;
                border: none;
                padding: 5px;
            }
        </style>
    </head>

    <body onload="onload()">
        <div id="map"></div>
        <div id="notification"></div>
        <div id="maptools">
            <label style="color: #989191; margin: 10px 0px">地理编码，根据地址获取经纬度坐标</label>
            <div class="divStyle">
                <span class="labeltxt">地址</span>
                <input id="address" type="text" value="北京市大兴区人民医院" />
            </div>
            <div class="divStyle">
                <span class="labeltxt">经纬度</span>
                <input id="lnglat" type="text" value="" readonly />
            </div>
            <div class="divStyle" style="text-align: center"><button id="search">地址 --> 经纬度</button></div>
        </div>
    </body>
    <script>
        function onload() {
            // 初始化地图
            let map = L.map('map', {
                center: [30.543, 114.397],
                zoom: 4,
                zoomControl: false,
                crs: L.CRS.TianDiTu_WGS84CRS
            });
            layergroup = L.layerGroup();
            layergroup.addTo(map);
            // // 添加天地图中文矢量注记
            L.kqmap.mapping.tiandituTileLayer({ layerType: 'vec', isDegree: true }).addTo(layergroup);
            L.kqmap.mapping.tiandituTileLayer({ layerType: 'cva', isDegree: true }).addTo(layergroup);

            var marker = null;
            $('#search')
                .kendoButton({
                    click: function () {
                        if (marker) {
                            marker.remove();
                            marker = null;
                        }
                        var keyWord = $('#address').val();
                        const params = {
                            serviceid: kqcloud.dlbmId,
                            keyword: keyWord
                        };
                        kqcloud
                            .apiGetDLBM(params)
                            .done(function (data) {
                                if (data && data.code === 200) {
                                    var location = data.content.data[0].location;
                                    var json = Terraformer.WKT.parse(location); // wkt转成geojson格式
                                    var flip = turf.flip(json);
                                    $('#lnglat').val(json.coordinates.toString());
                                    var icon = L.icon({
                                        iconUrl: '../images/marker.png',
                                        iconSize: [32, 32]
                                    });

                                    marker = L.marker(flip.coordinates, {
                                        icon: icon
                                    }).addTo(map);
                                } else {
                                    notification.show({ message: '根据地址查询位置失败！' }, 'error');
                                }
                            })
                            .fail(function (err) {
                                console.log(error);
                                notification.show({ message: '根据地址查询位置失败！' }, 'error');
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
                            type: 'error',
                            template: `<div>#= message #</div>`
                        }
                    ]
                })
                .data('kendoNotification');
        }
    </script>
</html>
```

