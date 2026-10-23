# 4_2_1_rasteranalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_2_1_rasteranalysis.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome"
        src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/kqcloud.api.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css" />
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/formatJson.js"></script>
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
            background-color: #0C0C0C;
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
            <span>图层：</span>
            <input id="layer" />
        </div>
    </div>
    <div id="loading" style="display: none">
        <div class="loading-container">
            <p class="loadingText">Loading</p>
        </div>
    </div>
</body>
<script type="text/javascript">
    function onload() {


        // 初始化地图
        var map = L.map('map', {
            center: [37.1207275390625, 100.1207275390625],
            zoom: 9,
            zoomControl: false,
            crs: L.CRS.TianDiTu_WGS84CRS
        });
        layergroup = L.layerGroup();
        layergroup.addTo(map);
        // 添加天地图中文矢量注记
        L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
        L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);

        let wms_layer = kqcloud.kqcloud_ip + "/kqcloudserver/wms";

        //等高线图层
        contourLineLayer = L.kqmap.mapping.wmsLayer(wms_layer, {
            layers: kqcloud.ex_DEM,
            styles: 'R-等高线',
            version: "1.1.0",
        });
        //计算分析图层
        calcLayer = L.kqmap.mapping.wmsLayer(wms_layer, {
            layers: kqcloud.ex_May843,
            styles: 'R-render-nvdi',
            version: "1.1.0",
        });
        //初始化容器
        $("#layer").kendoDropDownList({
            dataSource: [
                { text: '等高线', value: kqcloud.ex_DEM },
                { text: '公式计算', value: kqcloud.ex_May843 },
            ],
            dataTextField: "text",
            dataValueField: "value",
            index: 1,
            change: onChange,
        }).data('kendoDropDownList');
        //右下角提示框
        var notification = $("#notification").kendoNotification({
            position: {
                pinned: true,
                bottom: 12,
                right: 12
            },
            autoHideAfter: 2000,
            stacking: "up",
            templates: [{
                type: "info",
                template: `<div>#= message #</div>`
            }]
        }).data("kendoNotification");
        onChange();
        //切换图层
        function onChange() {
            const value = $("#layer").val();
            $("#loading").css("display", "block");
            if (value === kqcloud.ex_DEM) {
                calcLayer.remove();
                contourLineLayer.addTo(map);
                map.setView([35.681095883537264, 105.1207275390625], 5);
                $("#loading").css("display", "none");
            } else if (value === kqcloud.ex_May843) {
                contourLineLayer.remove()
                calcLayer.addTo(map);
                map.setView([37.1207275390625, 100.1207275390625], 9);
                $("#loading").css("display", "none");
            }
            notification.show({
                message: "切换成功"
            }, "info");
        };


    }
</script>

</html>
```

