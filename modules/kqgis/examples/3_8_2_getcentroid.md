# 3_8_2_getcentroid

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_8_2_getcentroid.html`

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
    <link rel="stylesheet" href="../css/demo.css" />
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/tools.js"></script>
    <script src="../js/formatJson.js"></script>

    <style>
        #maptools {
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            font-size: 12px;
            z-index: 99999;

            opacity: 0.85;
            background-color: black;
            display: flex;
            flex-wrap: wrap;
            height: 330px;
            width: 236px;
            color: white;
            border-radius: 4px;
        }

        #maptools div {
            margin: 8px;
            width: 100%;
        }

        #result {
            margin-top: 5px;
            width: 100%;
            height: 250px;
            overflow-x: hidden;
        }

        #result::-webkit-scrollbar {
            width: 5px;
        }

        #result::-webkit-scrollbar-track {
            display: none;
        }

        #result::-webkit-scrollbar-thumb {
            background-color: grey;
            border-radius: 2px;
        }

        #maptools .k-dropdown {
            width: 160px;
            box-shadow: 2px 2px 2px #888888;
        }

        #maptools button {
            width: 100px;
            box-shadow: 2px 2px 2px #888888;
        }

        body .layer_bg .layui-layer-title {
            color: white;
            background-color: rgba(24, 24, 24, 0.8);
            border-bottom-color: grey;
        }

        body .layer_bg .layui-layer-content {
            background-color: rgba(24, 24, 24, 0.8);
        }

        body .layer_bg .layui-table-header {
            border-color: grey;
        }

        body .layer_bg .layui-table-header tr {
            color: white;
            background: rgba(48, 48, 48, 0.95);
        }

        body .layer_bg .layui-table-header tr th {
            border-color: grey;
        }

        body .layer_bg .layui-table-body tr {
            color: white;
            background: rgba(48, 48, 48, 0.9);
        }

        body .layer_bg .layui-table-body tr td {
            border-color: grey;
        }

        body .layer_bg .layui-table-view {
            border-color: grey;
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
        <div>
            <span>查询结果</span>
            <textarea id="result" class="k-textbox" style="resize: none" readonly="readonly"></textarea>
        </div>
        <div>
            <button id="get">获取中心点</button>
            <button id="reset">重置</button>
        </div>
    </div>

    <div id="notification"></div>

    <script type="text/javascript">

        function onload() {
            // 初始化地图
            let map = L.map("map", {
                center: [30.543, 114.397],
                zoom: 6,
                zoomControl: false
            });
            L.kqmap.mapping.gaodeTileLayer({ layerType: "vec", }).addTo(map);

            // 初始化kendo容器
            var addButton = $("#add").kendoButton().data("kendoButton");
            var deleteButton = $("#delete").kendoButton({
                enable: false
            }).data("kendoButton");

            // 加载湖北数据
            $.get("../data/hubei.geojson", function (geoJSON) {
                L.geoJson(geoJSON, {
                    style: {
                        color: 'red',
                        weight: 2
                    }
                }).addTo(map);

                geoJSON = getGeomFromFeatureCollection(geoJSON);

                var gmlCoordinatesString = "";
                geoJSON.geometries[0].coordinates[0].forEach(function (val) {
                    gmlCoordinatesString += val[1] + "," + val[0] + " ";
                });

                // 接口options
                var options = {};
                options.request = 'Execute';
                options.identifier = 'Centroid';

                options.inputData = `<wps:Execute
                    xmlns:wps="http://www.opengis.net/wps/1.0.0"
                    xmlns:xlink="http://www.w3.org/1999/xlink"
                    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                    xmlns:gml="http://www.opengis.net/gml"
                    xmlns:ows="http://www.opengis.net/ows/1.1" service="WPS" version="1.0.0" xsi:schemaLocation="http://www.opengis.net/wps/1.0.0">
                    <ows:Identifier>Centroid</ows:Identifier>
                    <wps:DataInputs>
                        <wps:Input>
                            <ows:Identifier>GMLInput</ows:Identifier>
                            <wps:Data>
                                <wps:ComplexData>
                                    <gml:Polygon srsName="EPSG:4326">
                                        <gml:outerBoundaryIs>
                                            <gml:LinearRing>
                                                <gml:coordinates>` + gmlCoordinatesString + `</gml:coordinates>
                                            </gml:LinearRing>
                                        </gml:outerBoundaryIs>
                                    </gml:Polygon>
                                </wps:ComplexData>
                            </wps:Data>
                        </wps:Input>
                    </wps:DataInputs>
                    <wps:ResponseForm>
                        <wps:ResponseDocument>
                            <wps:Output mimeType="text/xml; subtype=gml/2.1.2" asReference="false">
                                <ows:Identifier>Centroid</ows:Identifier>
                            </wps:Output>
                        </wps:ResponseDocument>
                    </wps:ResponseForm>
                </wps:Execute>`;

                var centerPoint = null;
                $("#get").on("click", async function () {
                    var url = service_ip + "/KQGis/rest/services/WPSServer/WPS";
                    var response = await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options));

                    var jsonData = xmlObj2json(response);
                    $("#result").val(JSON.stringify(jsonData));
                    var position = jsonData["wps:ExecuteResponse"]["wps:ProcessOutputs"]["wps:Output"]["wps:Data"]["wps:ComplexData"]["gml:Point"]["gml:coordinates"];
                    var coordinates = position.split(",");

                    centerPoint = L.marker(coordinates).addTo(map);
                });

                $("#reset").on("click", function () {
                    $("#result").val("");
                    if (centerPoint) {
                        map.removeLayer(centerPoint);
                        centerPoint = null;
                    }
                });
            }
            );
        }


    </script>
</body>

</html>
```

