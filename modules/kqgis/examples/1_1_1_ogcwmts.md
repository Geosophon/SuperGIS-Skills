# 1_1_1_ogcwmts

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_1_1_ogcwmts.html`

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

    var worldStreetMapLayer, worldImageryLayer, china3857Layer, jingjin3857Layer, map, layergroup;
    var vecLayer = L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"});

    function changeLayers(value) {
        layergroup.clearLayers();

        if (value === 'world_street_map') {
            worldStreetMapLayer.addTo(layergroup);
        }
        else if (value === 'world_imagery') {
            worldImageryLayer.addTo(layergroup);
        }
        else if (value === 'china3857') {
            vecLayer.addTo(layergroup);
            china3857Layer.addTo(layergroup);
            map.setView([30.543, 114.397], 4);
        }
        else if (value === 'jingjin3857') {
            vecLayer.addTo(layergroup);
            jingjin3857Layer.addTo(layergroup);
            map.setView([40, 116.3], 7);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    }

    function onload() {
        var data = [
            {text: "中国行政区", value: "china3857"},
            {text: "京津冀地区", value: "jingjin3857"},
            {text: "World_Street_Map", value: "world_street_map"},
            {text: "World_Imagery", value: "world_imagery"},
        ];

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: data,
            index: 0,
            change: onChange
        });

        // 设置resolutions
        var resolutions = [];
        var worldStreetMapUrl = "https://services.arcgisonline.com/arcgis/rest/services/World_Street_Map/MapServer/WMTS";
        var worldImageryUrl = "http://services.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer/WMTS";
        var china3857Url = service_ip + "/KQGis/rest/services/china3857/MapServer/WMTS";
        var jingjin3857Url = service_ip + "/KQGis/rest/services/jingjin3857/MapServer/WMTS";

        for (var i = 0; i < 24; i++) {
            resolutions.push(156543.03392800014 / (Math.pow(2, i)));
        }

        // 初始化地图
        map = L.map('map', {
            center: [30.59, 114.1],
            zoom: 4,
            zoomControl: false,

            crs: new L.Proj.CRS("EPSG:3857",
                {
                    origin: [-20037508.342787, 20037508.342787],
                    resolutions: resolutions,
                    bounds: L.bounds([-20037508.342787, -20037508.342787], [20037508.342787, 20037508.342787])
                })
        });

        layergroup = L.layerGroup();
        layergroup.addTo(map);

        // 添加wmts图层
        worldStreetMapLayer = L.kqmap.mapping.wmtsLayer(worldStreetMapUrl,
            {
                layer: [0],
                style: "default",
                tilematrixSet: "default028mm",
                format: "image/png"
            }
        );

        worldImageryLayer = L.kqmap.mapping.wmtsLayer(worldImageryUrl,
            {
                layer: [0],
                style: "default",
                tilematrixSet: "default028mm",
                format: "image/png"
            }
        );

        china3857Layer = L.kqmap.mapping.wmtsLayer(china3857Url,
            {
                layer: [1],
                style: "default",
                tilematrixSet: "default028mm",
                format: "image/png"
            }
        );

        jingjin3857Layer = L.kqmap.mapping.wmtsLayer(jingjin3857Url,
            {
                layer: [1, 2, 3, 4, 5, 6, 7],
                style: "default",
                tilematrixSet: "default028mm",
                format: "image/png"
            }
        );

        changeLayers('china3857');
    }

</script>
</body>
</html>
```

