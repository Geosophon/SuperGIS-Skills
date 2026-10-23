# 2_1_17_locatecurrentposition

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_1_17_locatecurrentposition.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,leaflet-locate"
          src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>
  <style>
      .info {
          padding: 6px 8px;
          font: 14px/16px Arial, Helvetica, sans-serif;
          color: white;
          opacity: 0.8;
          background-color: #0C0C0C;
          box-shadow: 2px 2px 2px #888888;
          border-radius: 5px;
          width: 250px;
      }
  </style>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false,
      attributionControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "img"}).addTo(map);

    L.control.locate({
      strings: {
        title: "点击定位到当前位置"
      }
    }).addTo(map);

    // info控件
    L.Control.Info = L.Control.extend({
      onAdd: function (map) {
        var control_html = L.DomUtil.create('div', 'info');
        var template = '<div>如果地图无法定位，可能是谷歌服务器不能访问。如需访问，请科学上网。</div>';
        setTimeout(function () {
          $(".info").append(template);
        });
        return control_html;
      }
    });
    L.control.info = function (opts) {
      return new L.Control.Info(opts);
    };
    L.control.info({position: 'bottomleft'}).addTo(map);
  }
</script>
</body>
</html>
```

