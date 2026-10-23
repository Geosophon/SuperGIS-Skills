# 1_2_6_rasterrender

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_2_6_rasterrender.html`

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

    #legend {
      padding: 10px 5px;
      max-height: 10000 px;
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

    function changeStyles(value) {
      wmsLayer.setParams({ styles: value });
      getLegendGraphic(value);
      notification.show({
        message: "更改样式！"
      }, "info");
    }

    function onChange() {
      var value = $("#selector").val();
      changeStyles(value);
    }

    var data = [
      { text: '植被', value: 'R-植被' },
      { text: '坡度图', value: 'R-坡度图' },
      { text: '总磷_趋势分析', value: 'R-总磷_趋势分析1-n' },
      { text: '土地覆盖', value: 'R-土地覆盖' },
    ];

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

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 0,
      change: onChange
    });

    // 初始化地图
    var map = L.map('map', {
      center: [10.681095883537264, 50.1207275390625],
      zoom: 3,
      zoomControl: false,
      crs: L.CRS.TianDiTu_WGS84CRS
    });
    layergroup = L.layerGroup();
    layergroup.addTo(map);
    // 添加天地图中文矢量注记
    L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
    L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);

    let wms_layer = kqcloud.kqcloud_ip + "/kqcloudserver/wms";
    //添加wms图层
    const wmsLayer = L.kqmap.mapping.wmsLayer(wms_layer, {
      layers: kqcloud.ex_dem,
      styles: "R-植被",
      version: "1.1.0",
    }).addTo(map);
    $("#legend").kendoListView({
      dataSource: [],
      template: kendo.template($("#javascriptTemplate").html())
    });
    getLegendGraphic("R-植被");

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

