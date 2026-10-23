# 4_2_2_vegetationorwaveanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_2_2_vegetationorwaveanalysis.html`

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
    <link rel="stylesheet" href="../css/loading.css">
    <style>
        #maptools {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: auto;
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            z-index: 99999;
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

        #maptools div:nth-of-type(1)>span:nth-of-type(1),
        #maptools div:nth-of-type(2)>span:nth-of-type(1),
        #maptools div:nth-of-type(3)>span:nth-of-type(1),
        #maptools div:nth-of-type(4)>span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
        }


        #maptools div:nth-of-type(2)>span:nth-child(2),
        #maptools div:nth-of-type(4)>span:nth-child(2),
        #maptools img {
            width: 100%;
        }



        #maptools input {
            padding-left: 2px;
            color: white;
            background-color: #0C0C0C;
            border-radius: 4px;
            border: 1px solid white;
            width: 300px;
            height: 30px;
            line-height: 30px;
        }

        #analysis {
            width: 100%;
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

    <div id="maptools">
        <div>
            <span>图层</span>
            <input type="text" value="ex_Landsat8" readonly>
        </div>
        <div>
            <span>分析类型</span>
            <input id="selector">
        </div>
        <div>
            <span>多波段过滤条件</span>
            <input id="option" type="text" value="_B4.tif,_B5.tif,_BQA.tif" readonly>
        </div>
        <div>
            <span>分析结果图层渲染色带</span>
            <span><img src="../images/BlueToRed.png" alt="BlueToRed"></span>
        </div>
        <button id="analysis" data-role="button" class="k-button" role="button" aria-disabled="false"
            tabindex="0">分析</button>
    </div>
    <div id="loading" style="display: none">
        <div class="loading-container">
            <p class="loadingText">Loading</p>
        </div>
    </div>
</body>

<script type="text/javascript">
    function onload() {
        var temporaryLayer, resultLayerID;
        var params = {};

        // 初始化地图
        var map = L.map('map', {
            center: [37.681095883537264, 92.1207275390625],
            zoom: 8,
            zoomControl: false,
            crs: L.CRS.TianDiTu_WGS84CRS
        });
        layergroup = L.layerGroup();
        layergroup.addTo(map);
        // 添加天地图中文矢量注记
        L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
        L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);

        let wms_layer = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
        //添加wms图层
        L.kqmap.mapping.wmsLayer(wms_layer, {
            layers: kqcloud.ex_Landsat8,
            version: "1.1.0",
        }).addTo(map);

        // 初始化kendo容器
        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: [
                { text: '植被分析', value: '植被分析' },
                { text: '水体分析', value: '水体分析' },

            ],
            index: 0,
            change: onChange
        }).data('kendDropDownList');
        //分析
        $("#analysis").click(function () {
            if (temporaryLayer) {
                temporaryLayer.remove();
            }
            $("#loading").css("display", "block");
            getLayer(params);
        }
        );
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
        //配置params
        function onChange() {
            var value = $("#selector").val();

            params.colorRamp = "BlueToRed";
            params.layerId = kqcloud.ex_Landsat8.split(':')[1];
            if (value === "植被分析") {
                params.fileFilter = "[_B4.tif,_B5.tif,_BQA.tif]";
                $("#option").val("_B4.tif,_B5.tif,_BQA.tif");
                params.layerName = "栅格分析_ex_Landsat8_植被指数";
                params.operator = "ndvi";
                params.style = "植被_Green";
            }
            else {
                params.fileFilter = "[_B3.tif,_B5.tif,_BQA.tif]";
                $("#option").val("_B3.tif,_B5.tif,_BQA.tif");
                params.layerName = "栅格分析_ex_Landsat8_水体指数";
                params.operator = "ndwi";
                params.style = "水体_Blue";
            }
        }

        //获取结果图层
        function getLayer(params) {
            kqcloud.rasterAnalysis(params).done(function (data) {
                if (data) {
                    $("#loading").css("display", "none");
                    resultLayerID = "kanq:" + data.content;
                    notification.show({
                        message: "分析成功"
                    }, "info");
                }
                temporaryLayer = L.kqmap.mapping.wmsLayer(wms_layer, {
                    layers: resultLayerID,
                    styles: params.style,
                    version: "1.1.0",
                }).addTo(map);
            }).fail(function (err) {
                $("#loading").css("display", "none");
                console.log(err);
                notification.show({
                    message: "分析失败"
                }, "info");
            });
        }

    }

</script>

</html>
```

