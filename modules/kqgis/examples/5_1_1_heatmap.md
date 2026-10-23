# 5_1_1_heatmap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_1_1_heatmap.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.heatmap"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>

    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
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

        #maptools .k-dropdown {
            width: 170px;
            box-shadow: 2px 2px 2px #888888;
        }
    </style>
</head>
<body onload="onload()">
<div id="map"></div>
<div id="maptools">
    <input id="selector"/>
</div>
<script type="text/javascript">

    var commomColorLayer, customColorLayer, map, layergroup;

    function changeLayers(value) {
        layergroup.clearLayers();

        if (value === 'common') {
            commomColorLayer.addTo(layergroup);
        } else if (value === 'custom_color') {
            customColorLayer.addTo(layergroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    };

    function onload() {
        var data = [
            {text: "热力图", value: "common"},
            {text: "自定义颜色", value: "custom_color"},
        ];

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: data,
            index: 0,
            change: onChange
        });

        // 初始化地图
        var map = L.map('map', {
            center: [39.92, 116.33],
            zoom: 11,
            zoomControl: false,
        });

        // 添加天地图 矢量图层
        L.kqmap.mapping.tiandituTileLayer({
            layerType: "vec",
        }).addTo(map);

        // 添加天地图 矢量注记图层
        L.kqmap.mapping.tiandituTileLayer({
            layerType: "cva",
        }).addTo(map);

        layergroup = L.layerGroup();
        layergroup.addTo(map);

        //定义热力点数量，加热力半径
        var heatNumbers = 150, heatRadius = 30;
        //加热力坐标信息数组
        var heatPoints = [];
        //遍历添加坐标信息
        for (var i = 0; i < heatNumbers; i++) {
            heatPoints[i] = [Math.random() * 0.28 + 39.78, Math.random() * 0.5 + 116.12, Math.random() * 80];
        }
        // 普通的热力图图层
        commomColorLayer = L.heatLayer(heatPoints, {
            radius: heatRadius,
            minOpacity: 0.5,
        });

        // 自定义颜色的热力图图层
        customColorLayer = L.heatLayer(heatPoints, {
            radius: heatRadius,
            minOpacity: 0.5,
            gradient: {0.4: 'blue', 0.65: 'lime', 1: 'red'}
        });

        changeLayers('common');
    }

</script>

</body>
</html>
```

