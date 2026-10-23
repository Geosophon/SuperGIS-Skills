# 1_3_11_osmmap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_11_osmmap.html`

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
    var normalLayer, bikeLayer, transportLayer, humanitarianLayer, map, layerGroup;

    function changeLayers(value) {
        layerGroup.clearLayers();

        if (value === "normal") {
            normalLayer.addTo(layerGroup);
        }
        else if (value === "bike") {
            bikeLayer.addTo(layerGroup);
        }
        else if (value === "transport") {
            transportLayer.addTo(layerGroup);
        }
        else if (value === "humanitarian") {
            humanitarianLayer.addTo(layerGroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    }

    function onload() {
        var data = [
            {text: "OSM标准", value: "normal"},
            {text: "OSM自行车地图", value: "bike"},
            {text: "OSM交通地图", value: "transport"},
            {text: "OSM人道主义地图", value: "humanitarian"},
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

        normalLayer = L.kqmap.mapping.osmTileLayer({layerType: "normal"});
        bikeLayer = L.kqmap.mapping.osmTileLayer({layerType: "bike"});
        transportLayer = L.kqmap.mapping.osmTileLayer({layerType: "transport"});
        humanitarianLayer = L.kqmap.mapping.osmTileLayer({layerType: "humanitarian"});

        changeLayers("normal");
    }

</script>
</body>
</html>
```

