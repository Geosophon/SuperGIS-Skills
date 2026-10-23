# 1_2_2_conditionrender

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_2_2_conditionrender.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome"
    src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/kqcloud.api.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <style>
    #maptools {
      margin: 8px 7px;
      position: absolute;
      left: 0px;
      top: 0px;
      font-size: 12px;
      z-index: 99999;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      border-radius: 4px;
    }

    .pane {
      padding: 10px;
    }

    #maptools .k-dropdown {
      width: 300px;
    }

    #maptools div:nth-of-type(1),
    #maptools div:nth-of-type(2),
    #maptools div:nth-of-type(3) {
      height: 70px;
      width: 300px;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      align-items: center;
    }

    .row {
      width: 100%;
    }

    #maptools div:nth-of-type(4) {
      height: 150px;
      width: 300px;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      align-items: center;
    }

    #maptools input {
      padding-left: 2px;
      color: white;
      background-color: #0C0C0C;
      border-radius: 4px;
      border: 1px solid white;
      width: 300px;
      height: 30px;
      line-height: 30px;
    }

    .btn {
      margin: 10px 0;
      margin-left: 16%;
      width: 80px;
      background-color: #5f5f5f;
      height: 30px;
      color: #fff;
      border: none;
      pointer-events: all;
      cursor: pointer;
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
  <div id="notification"></div>
  <div id="maptools">
    <div class="pane">
      <span class="row">图层</span>
      <input type="text" value="路网数据" readonly>
    </div>
    <div class="pane">
      <span class="row">空间条件（需转换成wkt格式）</span>
      <input type="text" id="space"
        value="POLYGON((107.14272816540743 27.825896790055133,115.29458363415743 27.825896790055133,115.29458363415743 33.07736163380513,107.14272816540743 33.07736163380513,107.14272816540743 27.825896790055133))"
        readonly>
    </div>
    <div class="pane">
      <span class="row">属性条件</span>
      <input id="property" />
    </div>
    <button id="reset" class="btn">重置</button>
    <button id="query" class="btn">过滤</button>
  </div>
  <script type="text/javascript">
    function onload() {
      var data = [
        { text: `"fclass" = 'primary_link'`, value: `"fclass" = 'primary_link'` },
        { text: '"code" = 5142', value: '"code" = 5142' },
        { text: `"oneway" = 'F'`, value: `"oneway" = 'F'` }
      ];

      $("#property").kendoDropDownList({
        dataTextField: "text",
        dataValueField: "value",
        dataSource: data,
        index: 0
      });
      // 初始化地图
      var map = L.map('map', {
        center: [30.543, 114.397],
        zoom: 4,
        zoomControl: false,
        crs: L.CRS.TianDiTu_WGS84CRS
      });
      layergroup = L.layerGroup();
      layergroup.addTo(map);
      // 添加高德全球中文矢量注记
      // L.kqmap.mapping.gaodeTileLayer({ layerGroup: "vec" }).addTo(map);
      // 添加天地图中文矢量注记
      L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
      L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);

      L.rectangle([[27.825896790055133, 107.14272816540743], [33.07736163380513, 115.29458363415743]], { color: "red", fillOpacity: 0 }).addTo(map);

      var chinaUrl = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
      var wmsLayer = L.kqmap.mapping.wmsLayer(chinaUrl, {
        layers: kqcloud.roads,
        styles: "L-线-蓝",
        useindex: false,// 当前样式若已经缓存，则需要加上该参数，否则看不到过滤效果
        version: "1.1.0"
      }).addTo(map);

      $("#query").kendoButton({
        click: function () {
          var spaceFilter = '( INTERSECTS(the_geom, ' + $("#space").val() + ') )';
          var propfilyer = $("#property").val();
          var cql_filter = spaceFilter + ' and (' + propfilyer + ')'
          wmsLayer.setParams({ cql_Filter: cql_filter });
        }
      }).data("kendoButton");;
      $("#reset").kendoButton({
        click: function () {
          wmsLayer.setParams({ cql_Filter: '1=1' });
        }
      }).data("kendoButton");;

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
    };
  </script>
</body>

</html>
```

