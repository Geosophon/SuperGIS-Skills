# 2_4_2_dynamicdisplayline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_2_dynamicdisplayline.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,snakeanim"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../data/route.js"></script>
    <style>
        #maptools {
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            font-size: 12px;
            z-index: 99999;
        }
        #maptools .k-button {
            width: 100px;
            box-shadow: 2px 2px 2px #888888;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>

<div id="maptools">
    <button id="selector">动态显示线</button>
</div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [52.543, 0],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.osmTileLayer({layerGroup: "normal"}).addTo(map);
    var trd = [63.5, 11], mad = [40.5, -3.5], lnd = [51.5, -0.5], ams = [52.3, 4.75], vlc = [39.5, -0.5];

    var route = L.featureGroup([
      L.marker(trd),
      L.polyline([trd, ams]),
      L.marker(ams),
      L.polyline([ams, lnd]),
      L.marker(lnd),
      L.polyline([lnd, mad]),
      L.marker(mad),
      L.polyline([mad, vlc]),
      L.marker(vlc)
    ], {
      snakingPause: 200
    });

    $("#selector").kendoButton();

    $("#selector").on("click", function () {
      route.addTo(map).snakeIn();
    });

  }
</script>
</body>
</html>
```

