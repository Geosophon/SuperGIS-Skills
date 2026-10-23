# 3_3_12_imageanalysisconditionaloperation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_3_12_imageanalysisconditionaloperation.html`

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
    <link rel="stylesheet" href="../css/loading.css">
    <style>
        .conditional_operation {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: 150px;
        }
        #maptools {
            display: flex;
            flex-direction: column;
            margin-top: 5px;
        }
        #maptools > div {
          margin: 10px 0;
        }
        #maptools > div button:nth-of-type(1) {
          width: 200px;
        }
        #maptools > div button:nth-of-type(2) {
          width: 96px;
        }
        #result {
            width: 300px;
            height: 100px;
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
<div id="loading" style="display: none">
    <div class="loading-container">
        <p class="loadingText">Loading</p>
    </div>
</div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    let map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    L.Control.ConditionalOperation = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'conditional_operation');
        var template = `<div id="maptools">
                            <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            <div>
                                <button id="run">栅格分析——条件运算</button>
                                <button id="download">下载</button>
                            </div>
                        </div>
                        `;
        setTimeout(function () {
          $(".conditional_operation").append(template);
        });

        return control_html;
      },

    });
    L.control.conditionalOperation = function(opts) {
      return new L.Control.ConditionalOperation(opts);
    };
    L.control.conditionalOperation({ position: 'topleft' }).addTo(map);

    setTimeout(function () {
      // 初始化kendo容器
      var runButton = $("#run").kendoButton().data("kendoButton");
      var downloadButton = $("#download").kendoButton({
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
      options.url = service_ip + "/KQGis/rest/services/shange";
      options.layerId1 = 1;           // 用于栅格影像分析的第一个图层的ID
      options.layerId2 = '';          // 用于栅格影像分析的第二个图层的ID
      options.type = 0;
      options.condition = 'Value>1000';
      options.querytype = KQCommon.CommonValues.rasterAnalysisTypes.condition_select;          // 查询类型

      $("#run").on("click", function () {
        $("#loading").css("display", "block");
        runButton.enable(false);

        var query = new L.kqmap.services.RasterAnalysis(options);
        query.queryAsync(onsuccess, onfailed);
      });

      var onsuccess = function (response) {
        $("#result").val(JSON.parse(response).url);
        notification.show({
          message: "请求成功"
        }, "info");
        $("#loading").css("display", "none");
        runButton.enable(true);
        downloadButton.enable(true);

        $("#download").on("click", function () {
          KQCommon.CommonTools.downloadFromUrl(JSON.parse(response).url);
          // window.open(JSON.parse(response).url);
        });
      };

      var onfailed = function () {
        setTimeout(function () {
          notification.show({
            message: "请求失败"
          }, "info");
          $("#loading").css("display", "none");
          runButton.enable(true);
        },1000)
      }
    })
  }
</script>
</body>
</html>
```

