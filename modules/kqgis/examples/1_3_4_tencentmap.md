# 1_3_4_tencentmap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_4_tencentmap.html`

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

    var vecClassic1Layer, vecClassic2Layer, vecInkLayer, sateTilesLayer, mapTilesLayer, demTilesLayer, map, layergroup;;

    function changeLayers(value) {
        layergroup.clearLayers();

        if (value === 'ink') {
            vecInkLayer.addTo(layergroup);
        } else if (value === 'sate') {
            sateTilesLayer.addTo(layergroup);
            vecClassic1Layer.addTo(layergroup);
        } else if (value === 'classic') {
            mapTilesLayer.addTo(layergroup);
        } else if (value === 'dem') {
            demTilesLayer.addTo(layergroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    };

    function onload() {
        var data = [
            {text: "暗色调地图", value: "ink"},
            {text: "经典地图", value: "classic"},
            {text: "卫星图", value: "sate"},
            {text: "地形图", value: "dem"},
        ];

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: data,
            index: 0,
            change: onChange
        });

        // 初始化地图
        map = L.map('map', {
            center: [30.543, 114.397],
            zoom: 3,
            zoomControl: false
        });

        layergroup = L.layerGroup();
        layergroup.addTo(map);

        vecClassic1Layer = L.kqmap.mapping.tencentTileLayer({layerType: "vec_classic_1"});
        vecClassic2Layer = L.kqmap.mapping.tencentTileLayer({layerType: "vec_classic_2"});
        vecInkLayer = L.kqmap.mapping.tencentTileLayer({layerType: "vec_ink"});
        sateTilesLayer = L.kqmap.mapping.tencentTileLayer({layerType: "sate_tiles"});
        mapTilesLayer = L.kqmap.mapping.tencentTileLayer({layerType: "map_tiles"});
        demTilesLayer = L.kqmap.mapping.tencentTileLayer({layerType: "dem_tiles"});

        vecClassic1Layer, vecClassic2Layer, vecInkLayer, sateTilesLayer, mapTilesLayer, demTilesLayer;

        changeLayers('ink');
    }

</script>
</body>
</html>
```

