# 3_1_8_differenceextanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_1_8_differenceextanalysis.html`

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
            width: 90px;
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
    <button id="add">多层差异分析</button>
    <button id="delete">清除分析图层</button>
</div>
<div id="notification"></div>
<div id="loading" style="display: none">
    <div class="loading-container">
        <p class="loadingText">Loading</p>
    </div>
</div>

<script type="text/javascript">
  function onload() {
    var resolutions = [];

    for (let i = 0; i < 19; i++) {
      resolutions.push(0.703125 * 2 / (Math.pow(2, i)));
    }

    // 初始化地图
    var map = L.map('map', {
      center: [39.7633601089751, 116.431666003349],
      zoom: 8,
      zoomControl: false,
      crs: new L.Proj.CRS("EPSG:4326",
        {
          origin: [-180.000000, 90.000000],
          resolutions: resolutions,
          bounds: L.bounds([-180.000000, -90.000000], [180.000000, 90.000000])
        })
    });

    // 添加wms图层
    let url = service_ip + "/KQGis/rest/services/jingjin4326/MapServer/export";
    L.kqmap.mapping.singleKanqLayer(url, {
      layers: [1],
      style: "default",
      format: "image/png",
      transparent: true
    }).addTo(map);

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

    // 接口options
    var options = {};
    var geometry = {"type":"FeatureCollection","features":[{"type":"Feature","properties":{"options":{"stroke":true,"color":"#3388ff","weight":4,"opacity":0.5,"fill":true,"fillColor":null,"fillOpacity":0.2,"showArea":true,"clickable":true,"_dashArray":null}},"geometry":{"type":"Polygon","coordinates":[[[115.94651229,39.40190218],[115.94651229,40.6330893],[116.77141198,40.6330893],[116.77141198,39.40190218],[115.94651229,39.40190218]]]}}],"proj4":"+proj=longlat +datum=WGS84 +no_defs","prj":"GEOGCS[\"GCS_WGS_1984\",DATUM[\"D_WGS_1984\",SPHEROID[\"WGS_1984\",6378137.0,298.257223563]],PRIMEM[\"Greenwich\",0.0],UNIT[\"Degree\",0.0174532925199433],AUTHORITY[\"EPSG\",4326]]"};
    options.url = service_ip + "/KQGis/rest/services/jingjin4326/queryserver/differenceext";
    options.geometry =  JSON.stringify(getGeomFromFeatureCollection(geometry));
    options.layerid1 = 3;
    options.layerid2 = 4;
    options.geoSRS = 'EPSG:4326';
    options.outSRS = 'EPSG:4326';

    // 绘制geometry区域
    var polygon = L.geoJson(geometry, {
      style: {
        "color": "blue",
        "weight": 1
      }
    }).addTo(map);

    // 多层差异分析
    var differentAnalysisResult = null;
    $("#add").on("click", function () {
      $("#loading").css("display", "block");
      addButton.enable(false);
      deleteButton.enable(false);
      var query = new L.kqmap.services.QueryBase(options);
      query.queryAsync(onsuccess, onfailed);

      // 清除分析图层
      $("#delete").on("click", function () {
        map.removeLayer(differentAnalysisResult);
        addButton.enable(true);
        deleteButton.enable(false);
      })
    });

    // 成功回调
    var onsuccess = function (response) {
      console.log(JSON.parse(response).result);
      $("#loading").css("display", "none");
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
      
    };

    // 失败回调
    var onfailed = function () {
      setTimeout(function () {
        $("#loading").css("display", "none");
        notification.show({
          message: "请求失败"
        }, "info");
        addButton.enable(true);
        deleteButton.enable(false);
        
      }, 1000);
    };
  }
</script>
</body>
</html>
```

