# 3_5_4_getfeatureclass

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_5_4_getfeatureclass.html`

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
            height: 90px;
            width: 200px;
            color: white;
            border-radius: 4px;
        }

        #maptools div {
            margin: 8px;
        }

        #maptools .k-dropdown {
            width: 120px;
            box-shadow: 2px 2px 2px #888888;
        }

        #maptools #feature-class {
            width: 175px;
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
    <div><label>要素类名: </label><input id="selector"/></div>
    <div>
        <button id="feature-class">获取要素类</button>
    </div>
</div>

<script type="text/javascript">
  function onload() {
      var data = [
          {text: "BaseMap_L", value: "1"},
          {text: "BaseMap_P", value: "2"},
          {text: "BaseMap_R", value: "3"},
          {text: "Captital_P", value: "4"},
          {text: "County_L", value: "5"},
          {text: "Landuse_R", value: "6"},
          {text: "MapDivision_L", value: "7"},
          {text: "Neighbor_P", value: "8"},
          {text: "Neighbor_R", value: "9"},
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

    $("#feature-class").kendoButton({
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
          request: "GetFeatureClass",
          datasourceId: selector.value(),
          featureClassName: selector.text(),
        };
        let response = JSON.parse(await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options)));

        if (response.resultcode == "success") {
          notification.show({message: "获取要素类成功。"}, "info");

          let data = [];
          let featureClass = response.result;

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

          layer.open({
            type: 1,
            title: "要数类",
            content: '<table id="feature-class-info"></table>',
            offset: [offset.top + 'px', offset.left + 'px'],
            skin: "layer_bg",
            resize: false,
          });

          // 填充数据表格
          layui.table.render({
            elem: '#feature-class-info',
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
          notification.show({message: "获取要素类失败。"}, "info");
        }
      }
    }).data("kendoButton");

  }
</script>
</body>
</html>
```

