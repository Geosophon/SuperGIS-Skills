# 3_5_2_getdatadirectory

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_5_2_getdatadirectory.html`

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
    <link rel="stylesheet" href="../css/loading.css">
    <link rel="stylesheet" href="../libs/layui/css/layui.css"/>
    <script type="text/javascript" src="../libs/layui/layui.all.js"></script>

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
            height: 100px;
            width: 136px;
            color: white;
            border-radius: 4px;
        }

        #maptools div {
            margin: 8px;
        }

        #maptools .k-dropdown {
            width: 60px;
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
    <div><label>数据源ID: </label><input id="selector"/></div>
    <div>
        <button id="datasource-directory">获取数据目录</button>
    </div>
</div>

<script type="text/javascript">
  function onload() {

    var data = [
      {text: "1", value: "1"},
      {text: "2", value: "2"},
      {text: "3", value: "3"},
    ];

    var selector = $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 0,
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
        var url = service_ip + "/KQGis/rest/services/jingjin_ds/DataServer/proc";
        var options = {
          request: "GetCatalog",
          datasourceId: selector.value()
        };
        let response = JSON.parse(await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options)));

        if (response.resultcode == "success") {
          notification.show({message: "获取数据目录成功。"}, "info");

          let data = [];
          let featureClasses = response.result.featureClasses;

          for (let i = 0; i < featureClasses.length; ++i) {
            let featureClass = featureClasses[i];

            // 格式化范围 保留三位小数
            var rect = featureClass.rect;
            rect = rect.map(function (value) {
              return value.toFixed(3);
            });

            data.push({
              name: featureClass.name,
              type: "Data Service",                             // 暂时写死
              rect: rect,
              spatialReference: featureClass.spatialReference,
            })
          }

          layer.open({
            type: 1,
            title: "数据目录",
            content: '<table id="datasource-directory-info"></table>',
            offset: [offset.top + 'px', offset.left + 'px'],
            skin: "layer_bg",
            resize: false,
          });

          // 填充数据表格
          layui.table.render({
            elem: '#datasource-directory-info',
            width: width,
            height: height,

            cols: [[ //标题栏
              {field: 'name', title: '名称', width: 120},
              {field: 'type', title: '类型', width: 120},
              {field: 'rect', title: '范围', width: 260},
              {field: 'spatialReference', title: '空间参考', width: 395},
            ]],

            data: data,
          });
        } else {
          notification.show({message: "获取数据目录失败。"}, "info");
        }
      }
    }).data("kendoButton");

  }
</script>
</body>
</html>
```

