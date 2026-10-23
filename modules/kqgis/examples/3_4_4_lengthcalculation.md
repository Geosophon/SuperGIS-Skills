# 3_4_4_lengthcalculation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_4_4_lengthcalculation.html`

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
        .length_calculation {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 250px;
            height: 80px;
        }
        #maptools {
            display: flex;
            flex-direction: column;
            margin-top: 5px;
        }
        #length {
            width: 250px;
        }
        #calculate {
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

    L.Control.LengthCalculation = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'length_calculation');
        var template = `<div id="maptools">
                            <input id="length" type="text" class="k-input k-textbox">
                            <button id="calculate">计算长度</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".length_calculation").append(template);
        });

        return control_html;
      },

    });
    L.control.lengthCalculation = function(opts) {
      return new L.Control.LengthCalculation(opts);
    };
    L.control.lengthCalculation({ position: 'topleft' }).addTo(map);

    var coordinates = [[30.490096, 114.561665], [30.480629, 114.573338], [30.499563, 114.585011]];
    var polyline = L.polyline(coordinates, {color: 'red'}).addTo(map);
    map.fitBounds(polyline.getBounds());

    setTimeout(function () {
      // 初始化kendo容器
      $("#calculate").kendoButton().data("kendoButton");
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

      // 计算长度
      $("#calculate").on("click", function () {
        // 接口options
        var options = {};
        options.url = service_ip + "/KQGis/rest/services/jingjin4326";
        options.data = '{"type":"Polyline","coordinates":[[[114.561665, 30.490096], [114.573338, 30.480629],[114.585011, 30.499563]]]}';
        options.geoSRS = 'EPSG:4326';
        options.outSRS = 'EPSG:4326';

        var query = new L.kqmap.services.LengthCalculate(options);
        query.queryAsync(onsuccess, onfailed);
      });

      var onsuccess = function (response) {
        $("#length").val(JSON.parse(response).result[0].value + " 米");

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

