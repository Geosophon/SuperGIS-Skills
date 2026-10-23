# 3_1_4_featurecreateupdatedelete

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_1_4_featurecreateupdatedelete.html`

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
  <script src="../js/formatJson.js"></script>
  <script src="../js/tools.js"></script>
  <style>
    #maptools {
      margin: 8px 7px;
      position: absolute;
      left: 0px;
      top: 0px;
      font-size: 12px;
      z-index: 99999;
    }

    #maptools .k-button {
      width: 70px;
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
  <button id="create">要素入库</button>
  <button id="update">要素更新</button>
  <button id="delete">要素删除</button>
</div>
<div id="notification"></div>

<script type="text/javascript">

  // 通用请求的url
  var url = service_ip + "/KQGis/rest/services/jingjin_feature";
  // 要素入库操作图层id
  var layerId = 4;

  function onload() {
    // 设置resolutions
    var resolutions = [];

    for (let i = 0; i < 19; i++) {
      resolutions.push(0.703125 * 2 / (Math.pow(2, i)));
    }

    // 初始化地图
    var map = L.map('map', {
      center: [39.7633601089751, 116.431666003349],
      zoom: 7,
      zoomControl: false,
      crs: new L.Proj.CRS("EPSG:4326",
        {
          origin: [-180.000000, 90.000000],
          resolutions: resolutions,
          bounds: L.bounds([-180.000000, -90.000000], [180.000000, 90.000000])
        })
    });

    // 添加wms图层
    let wms_url = service_ip + "/KQGis/rest/services/jingjin_feature/MapServer/export";
    L.kqmap.mapping.singleKanqLayer(wms_url, {
      layers: [1],
      style: "default",
      format: "image/png",
      transparent: true
    }).addTo(map);

    setTimeout(function () {
      // 初始化kendo容器
      $("button").kendoButton().data("kendoButton")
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
          template: `<div class="new-mail">#= message #</div>`
        }]
      }).data("kendoNotification");


      // 要素入库
      $("#create").on("click", function () {
        var create_onsuccess = function () {
          notification.show({
            message: "要素入库成功"
          }, "info");
          // 拖拽地图来刷新要素
          setTimeout(function() {
            map.panBy([1, 0]);
          }, 100);
        };

        var create_onfailed = function () {
          notification.show({
            message: "要素入库失败"
          }, "info");
        }

        // 接口options
        var options = {};
        options.url = url;
        options.layerId = layerId;
        options.forceImport = true;
        options.data = encodeURI("{'type':'Feature','ID':'Feature1','geometry':{'type':'Polygon','coordinates':[[[113.03736605,40.8799731],[113.03736605,41.71587145],[113.97225237,41.71587145],[113.97225237,40.8799731],[113.03736605,40.8799731]]]},'properties':{'GEOMETRY':'1','AREA':'1','AREA_1':'1','LANDTYPE':'1','KANQDB_LENGTH':'1','KANQDB_AREA':'1'}}");
        options.geoSRS = 'EPSG:4326';
        options.outSRS = 'EPSG:4326';
        options.version = '2.0';
        var query = new L.kqmap.services.FeatureImport(options);
        query.queryAsync(create_onsuccess, create_onfailed);
      });

      // 要素更新
      $("#update").on("click", function () {

        var update_query_onsuccess = function (response) {
          var features = JSON.parse(response).result.features;

          if (features) {
            // 更新查询区域到的所有feature
            for (var i = 0; i < features.length; i++) {
              var OID = features[i].properties.OID;
              var OBJECTID = features[i].properties.OBJECTID;

              var sqlwhere = "";
              if (OID !== undefined) {
                sqlwhere += "OID = " + OID;
              } else if (OBJECTID !== undefined) {
                sqlwhere += "OBJECTID = " + OBJECTID;
              } else {
                return;
              }

              var options = {};
              options.url = url;
              options.layerId = layerId;
              options.data = encodeURI("{" + "'where': " + "'" + sqlwhere + "', 'type':'Feature','ID':'Feature1','geometry':{'type':'Polygon','coordinates':[[[113.49381055,41.89185005],[112.69640751,41.29242294],[113.50480921,40.64900118],[114.23622027,41.3034216],[113.49381055,41.89185005]]]},'properties':{'GEOMETRY':'','AREA':'','AREA_1':'','LANDTYPE':'','KANQDB_LENGTH':'','KANQDB_AREA':''}}");
              options.geoSRS = 'EPSG:4326';
              options.outSRS = 'EPSG:4326';
              options.version = '2.0';

              var query = new L.kqmap.services.FeatureUpdate(options);
              query.queryAsync(update_onsuccess, update_onfailed);
            }
          } else {
            notification.show({
              message: "未查询到要素"
            }, "info");
          }
        };

        var update_query_onfailed = function (e) {
          notification.show({
            message: "未查询到要素"
          }, "info");
        }

        var update_onsuccess = function () {
          notification.show({
            message: "要素更新成功"
          }, "info");
          // 拖拽地图来刷新要素
          setTimeout(function() {
            map.panBy([-1, 1]);
          }, 100);
        }

        var update_onfailed = function () {
          notification.show({
            message: "要素更新失败"
          }, "info");
        }

        var query_options = {};
        var geometry = {
          "type": "Polygon",
          "coordinates":[[[114.63217211872904,42.463780502570295],[112.21246635995197,42.463780502570295],[112.21246635995197,40.187057356811856],[114.63217211872904,40.187057356811856],[114.63217211872904,42.463780502570295]]]
        };
        query_options.url = url;
        query_options.layerId = layerId;
        query_options.geometry = JSON.stringify(geometry);
        query_options.startindex = 0;
        query_options.reqcount = 200;
        query_options.geoSRS = "EPSG:4326";
        query_options.outSRS = "EPSG:4326";
        // query_options.fields = "OID,GEOMETRY,AREA,AREA_1,LANDTYPE,USERID,KANQDB_LENGTH,KANQDB_AREA,#length#,#area#";
        query_options.fields = "OID,AREA,AREA_1,LANDTYPE,USERID,$length$,$area$";
        query_options.version = 2.0;

        // 信息查询指定区域，删除后再重新update，避免操作一般后ID丢失而无法更新
        var update_query = new L.kqmap.services.InfoQuery(query_options);
        update_query.queryAsync(update_query_onsuccess, update_query_onfailed);
      });

      // 要素删除
      $("#delete").on("click", function () {

        var delete_query_onsuccess = function (response) {
          var features = JSON.parse(response).result.features;
          if (features) {
            // 删除查询区域到的所有feature
            for (var i = 0; i < features.length; i++) {
              var OID = features[i].properties.OID;
              var OBJECTID = features[i].properties.OBJECTID;

              var sqlwhere = "";
              if (OID !== undefined) {
                sqlwhere += "OID=" + OID;
              } else if (OBJECTID !== undefined) {
                sqlwhere += "OBJECTID=" + OBJECTID;
              } else {
                return;
              }

              var options = {};
              options.url = url;
              options.layerId = layerId;
              if (sqlwhere !== "") {
                options.where = sqlwhere;
              }
              // options.geoSRS = 'EPSG:4326';
              // options.outSRS = 'EPSG:4326';
              options.version = '2.0';

              var query = new L.kqmap.services.FeatureDelete(options);
              query.queryAsync(delete_onsuccess, delete_onfailed);
            }
          } else {
            notification.show({
              message: "未查询到要素"
            }, "info");
          }
        }

        var delete_query_onfailed = function () {
          notification.show({
            message: "未查询到要素"
          }, "info");
        }

        var delete_onsuccess = function () {
          notification.show({
            message: "要素删除成功"
          }, "info");
          // 拖拽地图来刷新要素
          setTimeout(function() {
            map.panBy([0, -1]);
          }, 100);
        }

        var delete_onfailed = function () {
          notification.show({
            message: "要素删除失败"
          }, "info");
        }

        // 查询接口options
        var query_options = {};
        var geometry = {
          "type":"Polygon",
          // "coordinates":[[[114.5661801434897,42.36479253971123],[114.5661801434897,40.22005334443155],[112.30045566027115,40.22005334443155],[112.30045566027115,42.36479253971123],[114.5661801434897,42.36479253971123]]]
          'coordinates':[[[114.63217211872904,42.463780502570295],[112.21246635995197,42.463780502570295],[112.21246635995197,40.187057356811856],[114.63217211872904,40.187057356811856],[114.63217211872904,42.463780502570295]]]
        };
        query_options.url = url;
        query_options.layerId = layerId;
        query_options.geometry = JSON.stringify(geometry);
        query_options.startindex = 0;
        query_options.reqcount = 200;
        query_options.geoSRS = "EPSG:4326";
        query_options.outSRS = "EPSG:4326";
        // query_options.fields = "OID,GEOMETRY,AREA,AREA_1,LANDTYPE,USERID,KANQDB_LENGTH,KANQDB_AREA,#length#,#area#";
        query_options.fields = "OID,AREA,AREA_1,LANDTYPE,USERID,$length$,$area$";
        query_options.version = 2.0;

        var update_query = new L.kqmap.services.InfoQuery(query_options);
        update_query.queryAsync(delete_query_onsuccess, delete_query_onfailed);
      });

    });

  }
</script>
</body>
</html>
```

