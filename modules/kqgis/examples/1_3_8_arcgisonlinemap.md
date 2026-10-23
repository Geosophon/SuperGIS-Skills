# 1_3_8_arcgisonlinemap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_8_arcgisonlinemap.html`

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
            width: 235px;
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
    var NatGeo_World_MapLayer, USA_Topo_MapsLayer, World_ImageryLayer, World_Physical_MapLayer, World_Shaded_ReliefLayer, World_Street_MapLayer, World_Terrain_BaseLayer, World_Topo_MapLayer, map, layerGroup;

    function changeLayers(value) {
        layerGroup.clearLayers();

        if (value === "NatGeo_World_Map") {
            NatGeo_World_MapLayer.addTo(layerGroup);
        }
        else if (value === "USA_Topo_Maps") {
            USA_Topo_MapsLayer.addTo(layerGroup);
        }
        else if (value === "World_Imagery") {
            World_ImageryLayer.addTo(layerGroup);
        }
        else if (value === "World_Physical_Map") {
            World_Physical_MapLayer.addTo(layerGroup);
        }
        else if (value === "World_Shaded_Relief") {
            World_Shaded_ReliefLayer.addTo(layerGroup);
        }
        else if (value === "World_Street_Map") {
            World_Street_MapLayer.addTo(layerGroup);
        }
        else if (value === "World_Terrain_Base") {
            World_Terrain_BaseLayer.addTo(layerGroup);
        }
        else if (value === "World_Topo_Map") {
            World_Topo_MapLayer.addTo(layerGroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    }

    function onload() {
        var data = [
            {text: "ArcGisOnline-NatGeo_World_Map", value: "NatGeo_World_Map"},
            {text: "ArcGisOnline-USA_Topo_Maps", value: "USA_Topo_Maps"},
            {text: "ArcGisOnline-World_Imagery", value: "World_Imagery"},
            {text: "ArcGisOnline-World_Physical_Map", value: "World_Physical_Map"},
            {text: "ArcGisOnline-World_Shaded_Relief", value: "World_Shaded_Relief"},
            {text: "ArcGisOnline-World_Street_Map", value: "World_Street_Map"},
            {text: "ArcGisOnline-World_Terrain_Base", value: "World_Terrain_Base"},
            {text: "ArcGisOnline-World_Topo_Map", value: "World_Topo_Map"},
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

        NatGeo_World_MapLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "NatGeo_World_Map"});
        USA_Topo_MapsLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "USA_Topo_Maps"});
        World_ImageryLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "World_Imagery"});
        World_Physical_MapLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "World_Physical_Map"});
        World_Shaded_ReliefLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "World_Shaded_Relief"});
        World_Street_MapLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "World_Street_Map"});
        World_Terrain_BaseLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "World_Terrain_Base"});
        World_Topo_MapLayer = L.kqmap.mapping.arcgisonlineTileLayer({layerType: "World_Topo_Map"});

        changeLayers("NatGeo_World_Map")
    }

</script>
</body>
</html>
```

