# 3_3_3_differentialanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_3_3_differentialanalysis.html`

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
    <link rel="stylesheet" href="../css/loading.css">
    <style>
        #maptools {
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            font-size: 12px;
            z-index: 99999;
        }
        #maptools #add {
            width: 70px;
            box-shadow: 2px 2px 2px #888888;
        }
        #maptools #delete {
            width: 120px;
            box-shadow: 2px 2px 2px #888888;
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
    <button id="add">差异分析</button>
    <button id="delete">取消差异分析图层</button>
</div>
<div id="notification"></div>
<div id="loading" style="display: none">
    <div class="loading-container">
        <p class="loadingText">Loading</p>
    </div>
</div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    let map = L.map("map", {
      center: [34.7318, 111.27],
      zoom: 13,
      zoomControl: false
    });
    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    // 初始化kendo容器
    var addButton = $("#add").kendoButton().data("kendoButton");
    var deleteButton = $("#delete").kendoButton({
      enable: false
    }).data("kendoButton");
    var notification  = $("#notification").kendoNotification({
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

    $.get("../data/dltb.geojson", function(geoJSON) {
      console.log(geoJSON);

      L.geoJson(geoJSON, {style: style}).addTo(map);

      var coordinates = [[34.72,111.23],[34.69,111.23],[34.69,111.30],[34.72,111.30]];
      L.polygon(coordinates, {
        style: {
          "color": "green",
          "weight": 1
        }
      }).addTo(map);

      geoJSON = getGeomFromFeatureCollection(geoJSON);

      // 接口options
      var options = {};
      options.url = service_ip + "/KQGis/rest/services/jingjin4326";
      options.srcData = '{"type":"GeometryCollection","geometries":[{"type":"Polygon","coordinates":[[[111.23,34.72],[111.23,34.69],[111.30,34.69],[111.30,34.72]]]}]}';
      options.destData = JSON.stringify(geoJSON);
      options.geoSRS = 'EPSG:4326';
      options.outSRS = 'EPSG:4326';

      // 差异分析
      var differentAnalysisResult = null;
      $("#add").on("click", function () {
        $("#loading").css("display", "block");
        addButton.enable(false);
        deleteButton.enable(false);
        var query = new L.kqmap.services.GeometryDifferenceAnalysis(options);
        query.queryAsync(onsuccess, onfailed);

        // 取消叠置分析图层
        $("#delete").on("click", function () {
          map.removeLayer(differentAnalysisResult);
          addButton.enable(true);
          deleteButton.enable(false);
        })
      });

      // 成功回调
      var onsuccess = function (response) {
        console.log(JSON.parse(response).result);

        differentAnalysisResult = L.geoJSON(JSON.parse(response).result, {
          style: {
            "color": "red",
            "weight": 2
          }
        }).addTo(map);
        map.flyToBounds(differentAnalysisResult.getBounds());
        notification.show({
          message: "请求成功"
        }, "info");
        addButton.enable(false);
        deleteButton.enable(true);
        $("#loading").css("display", "none");
      };

      // 失败回调
      var onfailed = function () {
        setTimeout(function () {
          notification.show({
            message: "请求失败"
          }, "info");
          addButton.enable(true);
          deleteButton.enable(false);
          $("#loading").css("display", "none");
        }, 1000);
      };
    });
  }
</script>
</body>
</html>
```

