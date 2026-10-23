# 3_4_2_projectionsystemconversion

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_4_2_projectionsystemconversion.html`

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
        .geometry_projection_system {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: 300px;
        }
        #maptools {
            display: flex;
            flex-direction: column;
        }
        #maptools div:nth-of-type(1), #maptools div:nth-of-type(2) {
            height: 70px;
            width: 300px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(1), #maptools div:nth-of-type(2) > span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(2), #maptools div:nth-of-type(2) > span:nth-of-type(2) {
            width: 100%;
        }
        #switch {
            margin: 10px 0;
        }
        #maptools div:nth-of-type(3) {
            height: 120px;
            width: 300px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        #maptools div:nth-of-type(3) > span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
        }
        #result {
            width: 300px;
            height: 120px;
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

<script type="text/javascript">
  function onload() {
    // 初始化地图
    let map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    L.Control.GeometryProjectionSystem = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'geometry_projection_system');
        var template = `<div id="maptools">
                            <div>
                                <span>源空间参考</span>
                                <input value="EPSG:4326" id="prj" type="text">
                            </div>
                            <div>
                                <span>目标空间参考类型</span>
                                <input value="PRJ4" id="destType" type="text">
                            </div>
                            <div>
                                <span>转换后结果</span>
                                <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            </div>
                            <button id="switch">坐标投影转换</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".geometry_projection_system").append(template);
        });

        return control_html;
      },

    });
    L.control.geometryProjectionSystem = function(opts) {
      return new L.Control.GeometryProjectionSystem(opts);
    };
    L.control.geometryProjectionSystem({ position: 'topleft' }).addTo(map);

    setTimeout(function () {
      // 初始化kendo容器
      $("#prj").kendoDropDownList({
        dataSource: ["EPSG:4326", "EPSG:3857", "EPSG:4490"]
      }).data("kendoDropDownList");
      $("#destType").kendoDropDownList({
        dataSource: ["PROJ4", "EPSG", "WKT", "ESRI"]
      }).data("kendoDropDownList");
      $("#switch").kendoButton().data("kendoButton");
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

      $("#switch").on("click", function () {
        // 接口options
        var options = {};
        options.url = service_ip + "/KQGis/rest/services";
        options.prj = $("#prj").val();
        options.destType = $("#destType").val();

        var projection = new L.kqmap.services.GeometryProjectSystem(options);
        projection.queryAsync(onsuccess, onfailed);
      });

      var onsuccess = function (response) {
        console.log(formatJson(response));

        $("#result").val(formatJson(response));
        notification.show({
          message: "请求成功"
        }, "info");
      };

      var onfailed = function () {
        notification.show({
          message: "请求失败"
        }, "info");
      }

    });
  }
</script>
</body>
</html>
```

