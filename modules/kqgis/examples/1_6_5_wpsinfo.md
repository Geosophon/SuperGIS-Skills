# 1_6_5_wpsinfo

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_6_5_wpsinfo.html`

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
            height: 370px;
            width: 536px;
            color: white;
            border-radius: 4px;
        }

        #maptools div {
            margin: 3px;
            width: 100%;
        }

        #result {
            margin-top: 5px;
            width: 100%;
            height: 300px;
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
            margin-left: 8px;
            width: 160px;
            height: 24px;
        }

        #maptools #query {
            width: 116px;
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
            <lable>查询类别:</lable>
            <input id="selector"/>
        </div>
        <div>  
            <label id="hintText">查询结果:</label>
            <textarea id="result" class="k-textbox" style="resize: none"></textarea>
        </div>
    </div>

    <script type="text/javascript">
        async function onload() {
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

            var data = [
                {text: "Boundary", value: "Boundary"},
                {text: "Buffer", value: "Buffer"},
                {text: "Centroid", value: "Centroid"},
                {text: "Contains", value: "Contains"},
                {text: "ConvexHull", value: "ConvexHull"},
                {text: "Crosses", value: "Crosses"},
                {text: "Difference", value: "Difference"},
                {text: "Disjoint", value: "Disjoint"},
                {text: "Distance", value: "Distance"},
                {text: "Equals", value: "Equals"},
                {text: "Intersection", value: "Intersection"},
                {text: "Intersects", value: "Intersects"},
                {text: "SymDifference", value: "SymDifference"},
                {text: "Touches", value: "Touches"},
                {text: "Union", value: "Union"},
            ];

            async function onSelect(identifier) {
                var options = {};
                options.request = 'DescribeProcess';
                options.identifier = identifier;
                var url = service_ip + "/KQGis/rest/services/WPSServer/WPS";
                let response = await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options));

                $("#result").val(response);
            };

            var selector = $("#selector").kendoDropDownList({
                dataTextField: "text",
                dataValueField: "value",
                dataSource: data,
                index: 0,
                select: function(e) {
                    var dataItem = this.dataItem(e.item.index());
                    onSelect(dataItem.value);
                },
            }).data("kendoDropDownList");

            onSelect("Boundary");
        }
    </script>
</body>

</html>
```

