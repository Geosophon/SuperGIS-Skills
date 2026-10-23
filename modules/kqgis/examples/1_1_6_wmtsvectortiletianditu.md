# 1_1_6_wmtsvectortiletianditu

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_1_6_wmtsvectortiletianditu.html`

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
            margin: 8px 7px 0 50px;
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

    var tiandituELayer, tiandituTLayer, tiandituSLayer, map, layergroup;

    function changeLayers(value) {
        layergroup.clearLayers();

        if (value === 'tianditu-e-map') {
            tiandituELayer.addTo(layergroup);
        } else if (value === 'tianditu-t-map') {
            tiandituTLayer.addTo(layergroup);
        } else if (value === 'tianditu-s-map') {
            tiandituSLayer.addTo(layergroup);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    }

    function onload() {
        var data = [
            {text: '天地图-矢量地图', value: 'tianditu-e-map'},
            {text: '天地图-地形地图', value: 'tianditu-t-map'},
            {text: '天地图-卫星地图', value: 'tianditu-s-map'},
        ];

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: data,
            index: 0,
            change: onChange
        });

        var std_scales = [
            0.0000000016901635716000000153,
            0.0000000033803271432000000306,
            0.0000000067606542864000000611,
            0.0000000135213085728000001222,
            0.0000000270426171456000002444,
            0.0000000540852342912999966988,
            0.0000001081704685825999933975,
            0.000000216340937165199986795,
            0.0000004326818743303999735901,
        ];

        var resolutions = KQCommon.ComputeTools.stdScalesToResolutions(std_scales, 1);

        // 初始化地图
        map = L.map('map', {
            center: [20.03, -20.03],
            zoom: 3,
            minZoom: 3,

            crs: new L.Proj.CRS("EPSG:3857",
                {
                    origin: [-20037508.342787, 20037508.342787],
                    resolutions: resolutions,
                    bounds: L.bounds([-20037508.342787, -20037508.342787], [20037508.342787, 20037508.342787])
                })
        });

        layergroup = L.layerGroup();
        layergroup.addTo(map);

        // 添加wms tile图层
        var vector_tile_ip = 'http://113.57.110.41:8509';
        var url = vector_tile_ip + '/KQGis/rest/services/tianditu/MapServer/WMTS';

        tiandituELayer = L.kqmap.mapping.wmtsLayer(url,
            {
                layer: [1],
                style: "default",
                tilematrixSet: "default028mm",
                format: "image/png",
            }
        );
        tiandituELayer.addTo(layergroup);

        tiandituTLayer = L.kqmap.mapping.wmtsLayer(url,
            {
                layer: [10],
                style: "default",
                tilematrixSet: "default028mm",
                format: "image/png"
            }
        );

        tiandituSLayer = L.kqmap.mapping.wmtsLayer(url,
            {
                layer: [19],
                style: "default",
                tilematrixSet: "default028mm",
                format: "image/png"
            }
        );

        changeLayers('tianditu-e-map');
    }

</script>
</body>
</html>
```

