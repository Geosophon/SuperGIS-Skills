# 3_5_5_getfeature

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_5_5_getfeature.html`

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
        }

        #maptools #feature {
            width: 110px;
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
    <button id="feature">获取要素</button>
</div>

<script type="text/javascript">
  function onload() {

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

    $("#feature").kendoButton({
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
         request: "GetFeature",
         datasourceId: "3",
         featureClassName: "BaseMap_R",
        };
        let response = JSON.parse(await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options)));

        if (response.resultcode == "success") {
          notification.show({message: "获取要素成功。"}, "info");
          L.geoJSON(response.result.features, {
            style: style,
            onEachFeature: onEachFeature,
          }).addTo(map);

          map.flyToBounds(L.latLngBounds([38.567, 115.439], [41.041, 118.071]));

          function getColor(d) {
            return d > 1000 ? '#73B194' :
                d > 500 ? '#E6E8B1' :
                    d > 200 ? '#BEE394' :
                        d > 100 ? '#E4A76C' :
                            d > 50 ? '#DA6F53' :
                                d > 20 ? '#FEB24C' :
                                    d > 10 ? '#F27957' :
                                        '#C03A4C';
          }

          function style(feature) {
            return {
              weight: 0.1,
              opacity: 1,
              color: 'white',
              dashArray: '3',
              fillOpacity: 1,
              fillColor: getColor(feature.properties.Area)
            };
          }

          function onEachFeature(feature, layer) {
            layer.bindPopup('<div><div>面积: ' + feature.properties.Area + '</div><div>土地类型: ' + feature.properties.LANDTYPE + '</div></div>');
          }
        } else {
          notification.show({message: "获取要素失败。"}, "info");
        }
      }
    }).data("kendoButton");

  }
</script>
</body>
</html>
```

