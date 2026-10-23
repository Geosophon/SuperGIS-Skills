# 3_3_1_layerandgraphoverlayanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_3_1_layerandgraphoverlayanalysis.html`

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
    <style>
        .overlay_analysis {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: 200px;
        }
        #maptools {
            display: flex;
            flex-direction: column;
        }
        #maptools div {
            height: 50px;
            width: 300px;
            display: flex;
            justify-content: space-around;
            align-items: center;
        }
        #maptools div > span:nth-of-type(1) {
            display: flex;
            justify-content: flex-end;
            width: 110px;
            padding: 10px;
        }
        #maptools div > span:nth-of-type(2) {
            width: 200px;
        }
        #maptools button {
            margin: 10px 0;
        }
        #maptools button:nth-of-type(1) {
            margin-right: 5px;
            width: 155px;
        }
        #maptools button:nth-of-type(2) {
            margin-left: 5px;
            width: 135px;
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

<script type="text/javascript">
  function onload() {
    // 设置resolutions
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

    L.Control.OverlayAnalysis = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'overlay_analysis');
        var template = `<div id="maptools">
                            <div>
                                  <span>图层</span>
                                <input id="layer" type="text">
                            </div>
                            <div>
                                <span>原始面积或长度</span>
                                <input id="original" type="text">
                            </div>
                            <div>
                                <span>重叠面积或长度</span>
                                <input id="overlay" type="text">
                            </div>
                            <div>
                                <button id="analysis">图层与图形叠置分析</button>
                                <button id="cancel">取消叠置分析图层</button>
                            </div>
                        </div>
                        `;
        setTimeout(function () {
          $(".overlay_analysis").append(template);
        });

        return control_html;
      },

    });
    L.control.overlayAnalysis = function(opts) {
      return new L.Control.OverlayAnalysis(opts);
    };
    L.control.overlayAnalysis({ position: 'topleft' }).addTo(map);

    var geometry = {"type":"FeatureCollection","features":[{"type":"Feature","properties":{"options":{"stroke":true,"color":"#3388ff","weight":4,"opacity":0.5,"fill":true,"fillColor":null,"fillOpacity":0.2,"showArea":true,"clickable":true,"_dashArray":null}},"geometry":{"type":"Polygon","coordinates":[[[115.94651229,39.40190218],[115.94651229,40.6330893],[116.77141198,40.6330893],[116.77141198,39.40190218],[115.94651229,39.40190218]]]}}],"proj4":"+proj=longlat +datum=WGS84 +no_defs","prj":"GEOGCS[\"GCS_WGS_1984\",DATUM[\"D_WGS_1984\",SPHEROID[\"WGS_1984\",6378137.0,298.257223563]],PRIMEM[\"Greenwich\",0.0],UNIT[\"Degree\",0.0174532925199433],AUTHORITY[\"EPSG\",4326]]"};
    var polygon = L.geoJson(geometry, {
      style: {
        "color": "blue",
        "weight": 1
      }
    }).addTo(map);
    map.fitBounds(polygon.getBounds());

    setTimeout(function () {
      // 初始化kendo容器
      $("#layer").kendoDropDownList({
        dataSource: [
          {text:'Point图层', value: 2},
          {text:'Line图层', value: 3},
          {text:'Polygon图层', value: 4},
        ],
        dataTextField: "text",
        dataValueField: "value",
        index: 2,
        change: onChange
      }).data('kendoDropDownList');
      $("#name").kendoTextBox().data("kendoTextBox");
      $("#original").kendoTextBox().data("kendoTextBox");
      $("#overlay").kendoTextBox().data("kendoTextBox");
      var analysisButton = $("#analysis").kendoButton().data("kendoButton");
      var cancelButton = $("#cancel").kendoButton({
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

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      // 接口options
      var options = {};
      options.url = service_ip + "/KQGis/rest/services/jingjin4326";
      options.layerId = $("#layer").val();
      options.startindex = 0;
      options.reqCount = 200;
      options.geometry = JSON.stringify(getGeomFromFeatureCollection(geometry));
      options.geoSRS = 'EPSG:4326';
      options.outSRS = 'EPSG:4326';
      options.fields = '';
      options.where = '';
      options.version = 2.0;

      function onChange() {
        options.layerId = $("#layer").val();
      }

      // 叠置分析
      var overlayAnalysisLayer = null;
      $("#analysis").on("click", function () {
        var query = new L.kqmap.services.OverlapAnalysis(options);
        query.queryAsync(onsuccess, onfailed);

        // 取消叠置分析图层
        $("#cancel").on("click", function () {
          map.removeLayer(overlayAnalysisLayer);
          analysisButton.enable(true);
          cancelButton.enable(false);
        });
      });

      var onsuccess = function (response) {
        var AreaLength1 = 0, AreaLength2 = 0;
        for (var i = 0; i < JSON.parse(response).result.features.length; i++) {
          AreaLength1 += JSON.parse(response).result.features[i].properties.AreaLength1;
          AreaLength2 += JSON.parse(response).result.features[i].properties.AreaLength2;
        }
        $("#original").val(AreaLength1);
        $("#overlay").val(AreaLength2);
        overlayAnalysisLayer = L.geoJson(JSON.parse(response).result.features, {
          style: {
            "color": "red",
            "weight": 2
          }
        }).addTo(map);

        map.flyToBounds(L.geoJSON(JSON.parse(response).result).getBounds());

        notification.show({
          message: "请求成功"
        }, "info");
        analysisButton.enable(false);
        cancelButton.enable(true);
      };

      var onfailed = function () {
        notification.show({
          message: "请求失败"
        }, "info");
        analysisButton.enable(true);
        cancelButton.enable(false);
      }
    });
  }
</script>
</body>
</html>
```

