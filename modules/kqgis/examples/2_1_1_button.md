# 2_1_1_button

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_1_1_button.html`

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
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <style>
        .leaflet-control-container .leaflet-bar button {
            width: 100px;
        }
        .info {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 2,
      zoomControl: false,
      attributionControl: false
    });

    // 添加天地图 矢量图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "vec"
    }).addTo(map);

    // 添加天地图 矢量注记图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "cva"
    }).addTo(map);

    // info控件
    L.Control.Info = L.Control.extend({
      onAdd: function (map) {
        var control_html = L.DomUtil.create('div', 'info');
        var template = '<div>请点击地图上的按钮</div>';
        setTimeout(function () {
          $(".info").append(template);
        });
        return control_html;
      }
    });
    L.control.info = function(opts) {
      return new L.Control.Info(opts);
    };
    L.control.info({ position: 'bottomleft' }).addTo(map);

    L.easyButton('<i class="fa fa-button fa-lg">Button</i>', function () {
      L.popup()
        .setLatLng([32.538296076472512, 109.204681529419935])
        .setContent("<p>你点击了Button按钮！</p>")
        .openOn(map);
    }).addTo(map);
  }
</script>
</body>
</html>
```

