# 3_7_3_getfeatureclass

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_7_3_getfeatureclass.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/tools.js"></script>
    <script src="../js/formatJson.js"></script>
    <link rel="stylesheet" href="../css/loading.css">
    <link rel="stylesheet" href="../libs/layui/css/layui.css"/>
    <script type="text/javascript" src="../libs/layui/layui.all.js"></script>

    <style>
        #maptools {
          height: 450px;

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
          
          width: 236px;
          color: white;
          border-radius: 4px;
        }

        #maptools div {
            margin: 8px;
            width: 100%;
        }

        #options {
          margin-top: 3px;
          width: 100%;
          height: 100px;
        }

        #result{
          margin-top: 3px;
          width: 100%;
          height: 200px;
        }

        #result::-webkit-scrollbar, #options::-webkit-scrollbar {
            width: 5px;
        }
        #result::-webkit-scrollbar-track, #options::-webkit-scrollbar-track {
            display: none;
        }
        #result::-webkit-scrollbar-thumb, #options::-webkit-scrollbar-thumb {
            background-color: grey;
            border-radius: 2px;
        }

        #maptools .k-dropdown {
            width: 160px;
            box-shadow: 2px 2px 2px #888888;
        }

        #maptools #datasource-directory {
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

<div id="notification"></div>
<div id="map"></div>
<div id="maptools">
    <div>
      <label>要素类名: </label>
      <input id="selector"/>
    </div>
    <div>
      <label>options: </label>
      <textarea id="options" class="k-textbox" style="resize: none" readonly="readonly"></textarea>
    </div>
    <div>
      <span>查询结果</span>
      <textarea id="result" class="k-textbox" style="resize: none"></textarea>
    </div>
    <div>
        <button id="datasource-directory">获取要素类</button>
    </div>
</div>

<script type="text/javascript">
  function onload() {

    var data = [  
      {text: "BaseMap_L", value: "BaseMap_L"},
      {text: "Neighbor_P", value: "Neighbor_P"},
      {text: "Landuse_R", value: "Landuse_R"},
      {text: "MapDivision_L", value: "MapDivision_L"},
      {text: "Captital_P", value: "Captital_P"},
    ];

    var featureClass = "BaseMap_L";
    var options = {
          request: "GetFeatureClass",
          dbName: "D:/KQGIS Server/jingjin/BaseMap_L" + ".shp",
          FeatureClassName: "BaseMap_L",
          dbType: 21,
        };

    $("#options").val(formatJson(JSON.stringify(options)));

    var selector = $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 0,
      select: function(e) {
        var dataItem = this.dataItem(e.item.index());
        options = {
          request: "GetFeatureClass",
          dbName: "D:/KQGIS Server/jingjin/" + dataItem.value + ".shp",
          FeatureClassName: dataItem.value,
          dbType: 21,
        };
        $("#options").val(formatJson(JSON.stringify(options)));
      }
    }).data("kendoDropDownList");

    // 初始化地图
    var map = L.map('map', {
      center: [28.90, 80.40],
      zoom: 3,
      zoomControl: false,
    });

    // 添加智图 矢量图层 午夜蓝
    L.kqmap.mapping.gaodeTileLayer({layerType: "vec"}).addTo(map);

    // 计算offset
    var clientWidth = document.body.clientWidth;
    var clientHeight = document.body.clientHeight;
    var width = 900;
    var height = 260;
    var offset = {top: (clientHeight - height) / 2, left: (clientWidth - width) / 2};

    $("#datasource-directory").kendoButton({
      click: async function () {
        var notification = $("#notification").kendoNotification({
          position: {
            pinned: true,
            bottom: 12,
            right: 12
          },
          autoHideAfter: 2000,
          stacking: "up",
          templates: [{
            type: "info",
            template: `<div>#= message #</div>`
          }]
        }).data("kendoNotification");

        // 请求数据
        var url = service_ip + "/KQGis/rest/services/CatalogServer/proc";
        let response = JSON.parse(await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options)));

        if (response.resultcode == "success") {
          notification.show({message: "获取要素类成功。"}, "info");
          $("#result").val(formatJson(JSON.stringify(response)));
        } else {
          notification.show({message: "获取要素类失败。"}, "info");
        }
      }
    }).data("kendoButton");

  }
</script>
</body>
</html>
```

