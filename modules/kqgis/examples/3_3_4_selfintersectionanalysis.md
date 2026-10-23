# 3_3_4_selfintersectionanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_3_4_selfintersectionanalysis.html`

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
  <script src="../js/formatJson.js"></script>
  <style>
    .auto_correlation {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 300px;
      height: 405px;
    }
    #maptools {
      display: flex;
      flex-direction: column;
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
    #maptools div:nth-of-type(1) > span:nth-of-type(1),
    #maptools div:nth-of-type(2) > span:nth-of-type(1),
    #maptools div:nth-of-type(3) > span:nth-of-type(1) {
      width: 100%;
      padding: 10px;
    }
    #maptools div:nth-of-type(1) > span:nth-of-type(2),
    #maptools div:nth-of-type(2) > span:nth-of-type(2),
    #maptools div:nth-of-type(3) > span:nth-of-type(2) {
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
    #maptools div:nth-of-type(4) > span:nth-of-type(1) {
      width: 100%;
      padding: 10px;
    }
    #result {
      width: 100%;
      height: 150px;
    }
    #result::-webkit-scrollbar {
      width: 5px;
    }
    #result::-webkit-scrollbar-track {
      display: none;
    }
    #result::-webkit-scrollbar-thumb {
      background-color: grey;
      border-radius: 2px;
    }
    #analysis {
      margin: 10px 0;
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

    L.Control.AutoCorrelation = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'auto_correlation');
        var template = `<div id="maptools">
                            <div>
                                <span>图层</span>
                                <input id="layer" type="text">
                            </div>
                            <div>
                                <span>空间关系</span>
                                <input id="spatialRelMode" type="text">
                            </div>
                            <div>
                                <span>距离方式</span>
                                <input id="disType" type="text">
                            </div>
                            <div>
                                <span>分析结果</span>
                                <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            </div>
                            <button id="analysis">空间自相关分析</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".auto_correlation").append(template);
        });

        return control_html;
      },

    });
    L.control.autoCorrelation = function(opts) {
      return new L.Control.AutoCorrelation(opts);
    };
    L.control.autoCorrelation({ position: 'topleft' }).addTo(map);

    setTimeout(function () {
      // 初始化kendo容器
      $("#layer").kendoDropDownList({
        dataSource: [
          {text:'Polygon图层', value: 4},
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: layerOnChange
      }).data('kendoDropDownList');
      $("#spatialRelMode").kendoDropDownList({
        dataSource: [
          {text: '反距离', value: 0},
          {text: '反距离平方', value: 1},
          // {text: '固定距离', value: 2},
          {text: '无差别区域', value: 3}
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: spatialRelModeOnChange
      }).data("kendoDropDownList");
      $("#disType").kendoDropDownList({
        dataSource: [
          {text: '欧式距离', value: 0},
          {text: '曼哈顿距离', value: 1},
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: disTypeOnChange
      }).data("kendoDropDownList");
      $("#analysis").kendoButton().data("kendoButton");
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
      options.fieldName = "UserID";
      options.spatialRelMode = $("#spatialRelMode").val();
      options.disType = $("#disType").val();
      options.disThreshold = "";
      options.isRowStandard = true;

      function layerOnChange() {
        options.layerId = $("#layer").val();
      }

      function spatialRelModeOnChange() {
        options.spatialRelMode = $("#spatialRelMode").val();
      }

      function disTypeOnChange() {
        options.disType = $("#disType").val();
      }

      $("#analysis").on("click", function () {
        var query = new L.kqmap.services.AutoCorrelation(options);
        query.queryAsync(onsuccess, onfailed);
      });

      var onsuccess = function (response) {
        $("#result").val(
          "Moran's I 指数： " + JSON.parse(response).result.I + "\n" +
          "预期指数： " + JSON.parse(response).result.EI + "\n" +
          "方差： " + JSON.parse(response).result.VI + "\n" +
          "Z得分： " + JSON.parse(response).result.Z + "\n" +
          "P值： " + JSON.parse(response).result.P
        );
        notification.show({
          message: "请求成功"
        }, "info");
      };

      var onfailed = function () {
        notification.show({
          message: "请求失败"
        }, "info");
      }
    })
  }
</script>
</body>
</html>
```

