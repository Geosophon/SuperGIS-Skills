# 1_2_1_dynamicrender

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_2_1_dynamicrender.html`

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
  <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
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
    }

    #maptools #pane {
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      border-radius: 4px;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      padding: 10px;
    }

    #maptools .k-dropdown {
      width: 170px;
    }

    .k-notification-info {
      background-color: rgba(0, 0, 0, 0.5);
      border: none;
      padding: 8px 12px;
    }

    #legend {
      padding: 10px 5px;
      max-height: 500px;
      float: right;
      width: 320px;
      height: auto;
      margin: 8px 7px;
      position: absolute;
      right: 0px;
      top: 0px;
      z-index: 9999;
    }

    .legend {
      margin: 0 5px;
      padding: 0;
      height: 27px;
      vertical-align: middle;
    }

    .img {
      height: 24px;
      vertical-align: middle;
    }

    .legendLabel {
      margin-left: 8px;
      vertical-align: middle;
    }
  </style>
</head>

<body onload="onload()">
  <div id="map"></div>
  <div id="notification"></div>
  <div id="maptools">
    <div id="pane">
      <span>样式：</span>
      <input id="selector" />
    </div>
  </div>
  <div id="legend">
  </div>
</body>
<script id="javascriptTemplate" type="text/x-kendo-template">
  <div class="legend">
    <img src="data:image/png;base64,#:imageBase64 #" class="img"/><span class="legendLabel">#:label #</span>
  </div>
</script>
<script type="text/javascript">
  function onload() {
    var china4490Layer, map;

    function changeStyles(value) {
      china4490Layer.setParams({ styles: value });
      getLegendGraphic(value);
      notification.show({
        message: "更改样式！"
      }, "info");
    }

    //获取图例
    function getLegendGraphic(value) {
      kqcloud.getLegend(value).done(function (data) {
        if (data) {
          const legends = data.Legend;
          const dataSource = new kendo.data.DataSource({
            data: legends
          });
          const listView = $("#legend").data("kendoListView");
          listView.setDataSource(dataSource);
        }
      }).fail(function (err) {
        console.log(err);
      });
    }


    function onChange() {
      var value = $("#selector").val();
      changeStyles(value);
    }

    var data = [
      { text: '蓝', value: 'L-线-蓝' },
      { text: '红', value: 'L-线-红' },
      { text: '公路线-简约风', value: 'L-线-公路线-简约风' },
    ];

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 0,
      change: onChange
    });

    // 初始化地图
    map = L.map('map', {
      center: [35, 105],
      zoom: 4,
      zoomControl: false,
      crs: L.CRS.TianDiTu_WGS84CRS
    });
    layergroup = L.layerGroup();
    layergroup.addTo(map);
    // 添加天地图中文矢量注记
    L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
    L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);
    // 添加高德全球中文矢量注记
    // L.kqmap.mapping.gaodeTileLayer({ layerGroup: "vec" }).addTo(map);


    var chinaUrl = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
    // 添加wms图层  全国县级行政区
    china4490Layer = L.kqmap.mapping.wmsLayer(chinaUrl, {
      layers: kqcloud.roads,
      styles: "L-线-蓝",
      version: "1.1.0",
    }).addTo(map);
    $("#legend").kendoListView({
      dataSource: [],
      template: kendo.template($("#javascriptTemplate").html())
    });
    getLegendGraphic("L-线-蓝");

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
  }

</script>

</html>
```

