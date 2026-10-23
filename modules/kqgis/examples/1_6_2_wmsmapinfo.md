# 1_6_2_wmsmapinfo

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_6_2_wmsmapinfo.html`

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

        #maptools #pane {
            width: 300px;
            height: 32%0px;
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
    </style>
</head>
<body onload="onload()">
<div id="map"></div>
<div id="maptools">
    <div id="pane">
        <table width="100%">
            <tbody>
            <tr>
                <td colspan="2">
                    <span class="label">service url:</span>
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <textarea style="resize: none;height: 40px; width: 290px" class="content" rows="10" cols="26" data-bind="value: url" readonly="value"></textarea>
                </td>
            </tr>
            <tr>
                <td colspan="2">
                    <hr>
                </td>
            </tr>
            <tr>
                <td width="30%">
                    <span class="label">name:</span>
                </td>
                <td width="70%">
                    <input class="content" type="text" data-bind="value: name" readonly="value">
                </td>
            </tr>
            <tr>
                <td>
                    <span class="label">title:</span>
                </td>
                <td>
                    <input class="content" type="text" data-bind="value: title" readonly="value">
                </td>
            </tr>
            <tr>
                <td>
                    <span class="label">center:</span>
                </td>
                <td>
                    <input class="content" type="text" data-bind="value: center" readonly="value">
                </td>
            </tr>
            <tr>
                <td>
                    <span class="label">version:</span>
                </td>
                <td>
                    <input class="content" type="text" data-bind="value: version" readonly="value">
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
                <td>
                    <span class="label">bound maxx:</span>
                </td>
                <td>
                    <input class="content" type="text" data-bind="value: maxx" readonly="value">
                </td>
            </tr>
            <tr>
                <td>
                    <span class="label">bound maxy:</span>
                </td>
                <td>
                    <input class="content" type="text" data-bind="value: maxy" readonly="value">
                </td>
            </tr>
            <tr>
                <td>
                    <span class="label">bound minx:</span>
                </td>
                <td>
                    <input class="content" type="text" data-bind="value: minx" readonly="value">
                </td>
            </tr>
            <tr>
                <td>
                    <span class="label">bound miny:</span>
                </td>
                <td>
                    <input class="content" type="text" data-bind="value: miny" readonly="value">
                </td>
            </tr>
            </tbody>
        </table>
        <div id="mapinfo">
        </div>
    </div>
</div>
<script>
    var map, layergroup;
    var wmsInfo, infoModel, url;

    function changeLayers(index) {
        layergroup.clearLayers();

        var layerInfos = wmsInfo.getLayerInfos();
        var layerInfo = layerInfos[0].Layer[index];
        var bound = wmsInfo.getBoundingBox(layerInfo);

        infoModel.set("maxx", bound.getEast());
        infoModel.set("maxy", bound.getNorth());
        infoModel.set("minx", bound.getWest());
        infoModel.set("miny", bound.getSouth());

        var layer = L.kqmap.mapping.wmsLayer(url,
            {
                layers: layerInfo.Name,
            }
        );
        layer.addTo(layergroup);
    }

    function onChange() {
        var index = $("#selector").val();
        changeLayers(index);
    };

    async function demo() {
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

        url = "http://ows.mundialis.de/services/service?";
        var infoUrl = url + "&service=WMS&request=GetCapabilities";

        wmsInfo = L.kqmap.serviceInfoWMS(infoUrl);
        await wmsInfo.init();

        var layerInfos = wmsInfo.getLayerInfos();

        var data = [];
        var layer = layerInfos[0].Layer;
        for (var i = 0; i < layer.length; i++) {
            data.push({
                text: layer[i].Name,
                value: i,
            });
        }

        $("#selector").kendoDropDownList({
            dataTextField: "text",
            dataValueField: "value",
            dataSource: data,
            index: 0,
            change: onChange
        });

        var center = wmsInfo.getCenter();
        infoModel = kendo.observable({
            url: infoUrl,
            name: wmsInfo.getMapName(),
            title: wmsInfo.getMapTitle(),
            center: Number(center.lng).toFixed(3) + ', ' + Number(center.lat).toFixed(3),
            version: wmsInfo.getVersion(),
            maxx: '',
            maxy: '',
            minx: '',
            miny: '',
        });
        kendo.bind($("#pane"), infoModel);

        changeLayers(0);
    }

    function onload() {
        demo();
    }
</script>
</body>
</html>
```

