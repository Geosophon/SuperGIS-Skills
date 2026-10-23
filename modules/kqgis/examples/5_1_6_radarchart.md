# 5_1_6_radarchart

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_1_6_radarchart.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="radar"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
  function onload() {

    var map = L.map("map").setView([33.37, -96.12], 5);

    var osmAttribution =
        'Map data &copy; <a href="https://openstreetmap.org">OpenStreetMap</a> contributors';
    var leafletRadarAttribution =
        '<a href="https://github.com/rwev/leaflet-radar">Radar</a>';

    L.tileLayer(
        "https://tile-{s}.openstreetmap.fr/hot/{z}/{x}/{y}.png",
        {
          attribution: [
            osmAttribution,
            leafletRadarAttribution
          ].join(" | ")
        }
    ).addTo(map);

    L.control.radar({}).addTo(map);
  }
</script>
</body>
</html>
```

