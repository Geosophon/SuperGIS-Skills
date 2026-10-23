# 3_4_13_parsecad

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_4_13_parsecad.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,turf"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/tools.js"></script>
    <script src="../js/formatJSon.js"></script>
    <style>
        #maptools {
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            font-size: 12px;
            z-index: 99999;
        }

        #maptools button {
            border-width: 1px;
            border-color: white;
            width: 70px;
            box-shadow: 1px 1px 1px #888888;
        }

        #maptools #pane {
            width: 380px;
            height: 600px;
            color: white;
            opacity: 0.8;
            border-radius: 4px;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            padding: 10px;
        }

        #maptools textarea {
            /*color: white;*/
            /*background-color: #0C0C0C;*/
        }

        #maptools .label {
            font-weight: bold;
        }

        #maptools .content {
            padding-left: 2px;
            color: white;
            background-color: #0C0C0C;
            border-radius: 4px;
            border: 1px solid white;
            /*text-align: center;*/
        }

        #maptools textarea {
            text-align: left;

            resize: none;
            height: 440px;
            width: 370px;
            white-space: pre;   /*不换行*/
        }

        #maptools .label {
            padding-right: 2px;
        }

        #maptools input {
            width: 200px
        }

        textarea::-webkit-scrollbar {
            width: 5px;
            height: 5px;
            border-radius: 2px;
            background-color: #fff;
        }

        textarea::-webkit-scrollbar-thumb {
            border-radius: 2px;
            background-color: #aaa;
        }

        textarea::-webkit-scrollbar-track {
            box-shadow: inset 0 0 5px rgba(0, 0, 0, 0.3);
        }

        textarea::-webkit-scrollbar-corner {
            display: none;
        }

        .k-notification-info {
            background-color: rgba(0, 0, 0, 0.5);
            border: none;
            padding: 8px 12px;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="maptools">
    <div id="pane">
        <table width="100%">
            <tbody>
            <tr>
                <td width="30%">
                    <span class="label">GetLayers:</span>
                </td>
                <td width="70%">
                    <button id="getLayers" class="getLayersParseCAD">Query</button>
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <hr>
                </td>
            </tr>
            <tr>
                <td style="width: 80px;">
                    <span class="label">layer:</span>
                </td>
                <td>
                    <input style="width: 204px;" id="selector"/>
                </td>
            </tr>
            <tr>
                <td width="30%">
                    <span class="label">GetFeatures:</span>
                </td>
                <td width="70%">
                    <button id="getFeatures" class="getFeaturesParseCAD">Query</button>
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <hr>
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <span class="label">result:</span>
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <textarea class="content" rows="10" cols="26"
                              data-bind="value: result" readonly="value"></textarea>
                </td>
            </tr>
            </tbody>
        </table>
        <div id="mapinfo">
        </div>
    </div>
</div>
<div id="notification"></div>

<script type="text/javascript">
    let url;
    let infoModel;
    let getFeaturesParseCAD;

    function onsuccess(data) {
        infoModel.set("result", formatJson(JSON.stringify(data)));
    }

    function onfailed() {
        alert("Parse error!");
    }

    function onload() {
        var selectordata = [
            {text: "Point", value: 'Point'},
            {text: "Polyline", value: 'Polyline'},
            {text: "Polygon", value: 'Polygon'},
            // {text: "MultiPatch", value: 'MultiPatch'},
            // {text: "Annotation", value: 'Annotation'},
            // {text: "GC0000", value: 'GC0000'},
        ];

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: selectordata,
            index: 0,
            change: onChange
        });

        $("#getLayers").kendoButton().data("kendoButton");
        $("#getFeatures").kendoButton().data("kendoButton");

        // 初始化地图
        let map = L.map("map", {
            center: [30.543, 114.397],
            zoom: 6,
            zoomControl: false
        });
        L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

 //       url = "http://YOUR_KQGIS_HOST:20259" + "/KQGis/rest/services";
        url = service_ip + "/KQGis/rest/services";
        infoModel = kendo.observable({
            result: ""
        });

        let getLayersParseCAD = new KQCommon.ParseCAD;
        getLayersParseCAD.parseCADAsync({
            buttonclass: 'getLayersParseCAD',
            url: url,
            onsuccess,
            onfailed,
            method: "getLayers",
        });

        getFeaturesParseCAD = new KQCommon.ParseCAD;
        getFeaturesParseCAD.parseCADAsync({
            buttonclass: 'getFeaturesParseCAD',
            url: url,
            onsuccess,
            onfailed,
            method: "getFeatures",
            layername: "POINT",
        });

        kendo.bind($("#pane"), infoModel);
    }

    function onChange() {
        let index = $("#selector").val();
        getFeaturesParseCAD.parseCADAsync({
            buttonclass: 'getFeaturesParseCAD',
            url: url,
            onsuccess,
            onfailed,
            method: "getFeatures",
            layername: index,
        });
    };
</script>
</body>
</html>
```

