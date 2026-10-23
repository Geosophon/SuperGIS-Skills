# 1_4_1_picturelayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_4_1_picturelayer.html`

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

  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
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

    #maptools .k-dropdown {
      width: 170px;
      box-shadow: 2px 2px 2px #888888;
    }
  </style>
</head>
<body onload="onload()">
<div id="map"></div>
<script>
  var map, layergroup;

  function onload() {
    // 初始化地图
    map = L.map('map', {
      center: [40.7430785, -74.175995],
      zoom: 13,
      maxZoom: 14,
      zoomControl: false
    });

    layergroup = L.layerGroup();
    layergroup.addTo(map);

    L.kqmap.mapping.tiandituTileLayer({layerType: "vec"}).addTo(map);
    L.kqmap.mapping.tiandituTileLayer({layerType: "cva"}).addTo(map);

    var imageUrl = '../images/newark_nj_1922.jpg',
            imageBounds = [[40.712216, -74.22655], [40.773941, -74.12544]];
    L.imageOverlay(imageUrl, imageBounds, {
      opacity: 0.6,
    }).addTo(map);
  }
</script>
</body>
</html>
```

