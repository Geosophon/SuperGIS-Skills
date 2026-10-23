# 1_3_3_gaodemap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_3_gaodemap.html`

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
            width: 180px;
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
    var vecLayer, imgLayer, ciaLayer, prdLayer, srdLayer, drdLayer, tprLayer, tpmLayer, map, layerGroup;

    function changeLayers(value) {
        layerGroup.clearLayers();

        if (value === "vec") {
            vecLayer.addTo(layerGroup);
        }
        else if (value === "img") {
            imgLayer.addTo(layerGroup);
        }
        else if (value === "cia") {
            ciaLayer.addTo(layerGroup);
        }
        else if (value === "prd") {
            prdLayer.addTo(layerGroup);
        }
        else if (value === "srd") {
            srdLayer.addTo(layerGroup);
        }
        else if (value === "drd") {
            drdLayer.addTo(layerGroup);
        }
        else if (value === "tpr") {
            tprLayer.addTo(layerGroup);
        }
        else if (value === "tpm") {
            tpmLayer.addTo(layerGroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    }

    function onload() {
        var data = [
            {text: "高德地图全球矢量", value: "vec"},
            {text: "高德地图全球影像", value: "img"},
            {text: "高德地图影像注记", value: "cia"},
            {text: "高德地图道路标注纯图", value: "prd"},
            {text: "高德地图道路标注简图", value: "srd"},
            {text: "高德地图道路标注详图", value: "drd"},
            {text: "高德地图纯道路透明标注图", value: "tpr"},
            {text: "高德地图纯地标透明标注图", value: "tpm"},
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

        vecLayer = L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"});
        imgLayer = L.kqmap.mapping.gaodeTileLayer({layerType: "img"});
        ciaLayer = L.kqmap.mapping.gaodeTileLayer({layerType: "cia"});
        prdLayer = L.kqmap.mapping.gaodeTileLayer({layerType: "prd"});
        srdLayer = L.kqmap.mapping.gaodeTileLayer({layerType: "srd"});
        drdLayer = L.kqmap.mapping.gaodeTileLayer({layerType: "drd"});
        tprLayer = L.kqmap.mapping.gaodeTileLayer({layerType: "tpr"});
        tpmLayer = L.kqmap.mapping.gaodeTileLayer({layerType: "tpm"});

        changeLayers("vec");
    }
</script>
</body>
</html>
```

