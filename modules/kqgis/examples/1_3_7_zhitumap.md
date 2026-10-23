# 1_3_7_zhitumap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_7_zhitumap.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome"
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
    var ChinaOnlineCommunityLayer, ChinaOnlineStreetPurplishBlueLayer, ChinaOnlineStreetGrayLayer, ChinaOnlineStreetWarmLayer, ChinaOnlineCommunityENGLayer, ChinaOnlineCommunity_MobileLayer, map, layerGroup;

    function changeLayers(value) {
        layerGroup.clearLayers();

        if (value === "ChinaOnlineCommunity") {
            ChinaOnlineCommunityLayer.addTo(layerGroup);
        }
        else if (value === "ChinaOnlineStreetPurplishBlue") {
            ChinaOnlineStreetPurplishBlueLayer.addTo(layerGroup);
        }
        else if (value === "ChinaOnlineStreetGray") {
            ChinaOnlineStreetGrayLayer.addTo(layerGroup);
        }
        else if (value === "ChinaOnlineStreetWarm") {
            ChinaOnlineStreetWarmLayer.addTo(layerGroup);
        }
        else if (value === "ChinaOnlineCommunityENG") {
            ChinaOnlineCommunityENGLayer.addTo(layerGroup);
        }
        else if (value === "ChinaOnlineCommunity_Mobile") {
            ChinaOnlineCommunity_MobileLayer.addTo(layerGroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    }

    function onload() {
        var data = [
            {text: "智图彩色版", value: "ChinaOnlineCommunity"},
            {text: "智图蓝黑版", value: "ChinaOnlineStreetPurplishBlue"},
            {text: "智图灰色版", value: "ChinaOnlineStreetGray"},
            {text: "智图暖色版", value: "ChinaOnlineStreetWarm"},
            {text: "智图英文版", value: "ChinaOnlineCommunityENG"},
            {text: "智图移动版", value: "ChinaOnlineCommunity_Mobile"},
        ];

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: data,
            index: 0,
            change: onChange
        });

        // 初始化地图
        map = L.map("map", {
            center: [30.543, 114.397],
            zoom: 4,
            zoomControl: false
        });

        layerGroup = L.layerGroup();
        layerGroup.addTo(map);

        ChinaOnlineCommunityLayer = L.kqmap.mapping.geoqTileLayer({layerType: "ChinaOnlineCommunity"});
        ChinaOnlineStreetPurplishBlueLayer = L.kqmap.mapping.geoqTileLayer({layerType: "ChinaOnlineStreetPurplishBlue"});
        ChinaOnlineStreetGrayLayer = L.kqmap.mapping.geoqTileLayer({layerType: "ChinaOnlineStreetGray"});
        ChinaOnlineStreetWarmLayer = L.kqmap.mapping.geoqTileLayer({layerType: "ChinaOnlineStreetWarm"});
        ChinaOnlineCommunityENGLayer = L.kqmap.mapping.geoqTileLayer({layerType: "ChinaOnlineCommunityENG"});
        ChinaOnlineCommunity_MobileLayer = L.kqmap.mapping.geoqTileLayer({layerType: "ChinaOnlineCommunity_Mobile"});

        changeLayers("ChinaOnlineCommunity");
    }


</script>
</body>
</html>
```

