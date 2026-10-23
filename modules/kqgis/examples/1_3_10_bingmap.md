# 1_3_10_bingmap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_10_bingmap.html`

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
            width: 230px;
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

    var aerialLayer, aerialWithLabelsLayer, aerialWithLabelsOnDemandLayer, canvasDarkLayer, canvasLightLayer, canvasGrayLayer, roadLayer, roadOnDemandLayer, map, layergroup;

    function changeLayers(value) {
        layergroup.clearLayers();

        if (value === 'Aerial') {
            aerialLayer.addTo(layergroup);
        } else if (value === 'AerialWithLabels') {
            aerialWithLabelsLayer.addTo(layergroup);
        } else if (value === 'AerialWithLabelsOnDemand') {
            aerialWithLabelsOnDemandLayer.addTo(layergroup);
        } else if (value === 'CanvasDark') {
            canvasDarkLayer.addTo(layergroup);
        } else if (value === 'CanvasLight') {
            canvasLightLayer.addTo(layergroup);
        } else if (value === 'CanvasGray') {
            canvasGrayLayer.addTo(layergroup);
        } else if (value === 'Road') {
            roadLayer.addTo(layergroup);
        } else if (value === 'RoadOnDemand') {
            roadOnDemandLayer.addTo(layergroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    };

    function onload() {
        var data = [
            {text: "必应-Aerial", value: "Aerial"},
            {text: "必应-AerialWithLabels", value: "AerialWithLabels"},
            {text: "必应-AerialWithLabelsOnDemand", value: "AerialWithLabelsOnDemand"},
            {text: "必应-CanvasDark", value: "CanvasDark"},
            {text: "必应-CanvasLight", value: "CanvasLight"},
            {text: "必应-CanvasGray", value: "CanvasGray"},
            {text: "必应-Road", value: "Road"},
            {text: "必应-RoadOnDemand", value: "RoadOnDemand"},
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

        aerialLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "Aerial"});
        aerialWithLabelsLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "AerialWithLabels"});
        aerialWithLabelsOnDemandLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "AerialWithLabelsOnDemand"});
        canvasDarkLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "CanvasDark"});
        canvasLightLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "CanvasLight"});
        canvasGrayLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "CanvasGray"});
        roadLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "Road"});
        roadOnDemandLayer = L.kqmap.mapping.bingTileLayer({imagerySet: "RoadOnDemand"});

        changeLayers('Aerial');
    }

</script>
</body>
</html>
```

