# 3_6_3_shapecheck

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_6_3_shapecheck.html`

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
        .geometry_check {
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
        #result {
            margin-top: 5px;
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
        #check {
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
    // 初始化地图
    let map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    L.Control.GeometryCheck = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'geometry_check');
        var template = `<div id="maptools">
                            <div>
                                <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            </div>
                            <button id="check">图形检查</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".geometry_check").append(template);
        });

        return control_html;
      },

    });
    L.control.geometryCheck = function(opts) {
      return new L.Control.GeometryCheck(opts);
    };
    L.control.geometryCheck({ position: 'topleft' }).addTo(map);

    // 绘制需要查询的geometry
    var coordinates = [[30.0, 100.0], [30.0, 102.0], [32.0, 102.0], [32.0, 100.0], [28.0, 102.0]];
    var polyline = L.polyline(coordinates, {color: 'red'}).addTo(map);
    map.fitBounds(polyline.getBounds());

    setTimeout(function () {
      // 初始化kendo容器
      $("#check").kendoButton().data("kendoButton");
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

      $("#check").on("click", function () {
        // 接口options
        var options = {};
        options.url = service_ip + "/KQGis/rest/services/jingjin4326";
        options.geometries = '{"type":"Polygon", "coordinates":[[[100.0, 30.0], [102.0, 30.0], [102.0, 32.0], [100.0, 32.0], [102.0, 28.0]]]}';
        options.params = '{"PointLimit" : 0.0000001, "AreaLimit":"0.01"}';
        options.geoSRS = 'EPSG:4326';
        options.outSRS = 'EPSG:4326';

        var projection = new L.kqmap.services.GeometryCheck(options);
        projection.queryAsync(onsuccess, onfailed);
      });

      var onsuccess = function (response) {
        $("#result").val(formatJson(JSON.parse(response).result[0]));
        map.flyToBounds(polyline.getBounds());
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

