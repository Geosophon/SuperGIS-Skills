# 1_1_2_rest

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_1_2_rest.html`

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

    var jingjin3857Layer, china3857Layer, map, layergroup;

    function changeLayers(value) {
        layergroup.clearLayers();

        if (value === 'jingjin') {
            jingjin3857Layer.addTo(layergroup);
            map.setView([40, 116.3], 7);
        } else if (value === 'china') {
            china3857Layer.addTo(layergroup);
            map.setView([30.543, 114.397], 4);
        }
    }

    function onChange() {
        var value = $("#selector").val();
        changeLayers(value);
    }

    function onload() {
        var data = [
            {text: '京津冀地区', value: 'jingjin'},
            {text: '中国行政区', value: 'china'},
        ];

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: data,
            index: 0,
            change: onChange
        });

        // 设置resolutions
        var res = [];
        for (var i = 0; i < 18; i++) {
            res.push(156543.03392828687 / (Math.pow(2, i)));
        }

        // 初始化地图
        map = L.map('map', {
            zoomControl: false,
            center: [30.543, 114.397],
            zoom: 11,
            crs: new L.Proj.CRS("EPSG:3857",
                {
                    origin: [-20037508.3427892, 20037508.3427892],
                    resolutions: res,
                    bounds: L.bounds([-20037508.3427892, -20037508.3427892], [20037508.3427892, 20037508.3427892])
                })
        });

        layergroup = L.layerGroup();
        layergroup.addTo(map);

        L.kqmap.mapping.tiandituTileLayer({layerType: "vec"}).addTo(map);

        var jingjinUrl = service_ip + "/KQGis/rest/services/jingjin3857/MapServer/export";
        var chinaUrl = service_ip + "/KQGis/rest/services/china3857/MapServer/export";

        // 添加single KanqLayer图层
        jingjin3857Layer = L.kqmap.mapping.singleKanqLayer(jingjinUrl,
            {
                layers: [1],
                style: "default",
                format: "image/png",
                transparent: true,
            }
        );

        china3857Layer = L.kqmap.mapping.singleKanqLayer(chinaUrl,
            {
                layers: [1],
                style: "default",
                format: "image/png",
                transparent: true,
            }
        );

        changeLayers('jingjin');
    }

</script>
</body>
</html>
```

