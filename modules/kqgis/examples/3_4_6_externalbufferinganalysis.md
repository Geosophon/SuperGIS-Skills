# 3_4_6_externalbufferinganalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_4_6_externalbufferinganalysis.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <style>
        .buffering_analysis {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: 90px;
        }
        #maptools {
            display: flex;
            flex-direction: column;
        }
        #maptools div {
            width: 300px;
            display: flex;
            justify-content: space-around;
            align-items: center;
            margin-top: 5px;
        }
        #maptools div > span:nth-of-type(1) {
            display: flex;
            justify-content: flex-end;
            width: 80px;
            padding: 10px;
        }
        #maptools div > span:nth-of-type(2) {
            width: 200px;
        }
        #maptools div:nth-of-type(2) {
          margin-top: 10px;
        }
        #maptools button {
          width: 150px;
        }
        #maptools button:nth-of-type(1) {
          margin-right: 5px;
        }
        #maptools button:nth-of-type(2) {
          margin-left: 5px;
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
    // 初始化地图
    let map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    L.Control.BufferingAnalysis = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'buffering_analysis');
        var template = `<div id="maptools">
                            <div>
                                <span>缓冲半径(米)</span>
                                <input value="100" id="radius" type="text">
                            </div>
                            <div>
                                <button id="analysis">外缓冲分析</button>
                                <button id="delete">取消外缓冲分析图层</button>
                            </div>
                        </div>
                        `;
        setTimeout(function () {
          $(".buffering_analysis").append(template);
        });

        return control_html;
      },

    });
    L.control.bufferingAnalysis = function(opts) {
      return new L.Control.BufferingAnalysis(opts);
    };
    L.control.bufferingAnalysis({ position: 'topleft' }).addTo(map);

    var geo_src = {
      type:"Polygon",
      coordinates:[[[114.561665,30.490096],[114.561665,30.499563],[114.573338,30.499563],[114.573338,30.490096],[114.561665,30.490096]]]
    };
    var geoJSON = L.geoJson(geo_src, {
      style: {
        "color": "blue",
        "weight": 1
      }
    }).addTo(map);
    map.fitBounds(geoJSON.getBounds());

    setTimeout(function () {
      // 初始化kendo容器
      $("#radius").kendoNumericTextBox().data("kendoNumericTextBox");
      var analysisButton = $("#analysis").kendoButton().data("kendoButton");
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

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      var analysisLayer = null;
      // 外缓冲分析
      $("#analysis").on("click", function () {
        // 接口options
        var options = {};
        options.url = service_ip + "/KQGis/rest/services/jingjin4326";
        options.data = JSON.stringify(geo_src);
        options.geoSRS = 'EPSG:4326';
        options.outSRS = 'EPSG:4326';
        options.sideType = 'outer';
        options.radius = Number.parseFloat($("#radius").val());
        options.version = '2.0';

        var query = new L.kqmap.services.BufferAnalysis(options);
        query.queryAsync(onsuccess, onfailed);

      });

      var onsuccess = function (response) {
        analysisLayer = L.geoJson(JSON.parse(response).result, {
          style: {
            "color": "red",
            "weight": 1
          }
        }).addTo(map);

        map.flyToBounds(geoJSON.getBounds());

        notification.show({
          message: "请求成功"
        }, "info");

        analysisButton.enable(false);
        deleteButton.enable(true);

        $("#delete").on("click", function () {
          map.removeLayer(analysisLayer);

          analysisButton.enable(true);
          deleteButton.enable(false);
        });
      };

      var onfailed = function () {
        notification.show({
          message: "请求失败"
        }, "info");

        analysisButton.enable(true);
        deleteButton.enable(false);
      }
    });
  }
</script>
</body>
</html>
```

