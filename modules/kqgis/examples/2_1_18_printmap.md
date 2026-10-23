# 2_1_18_printmap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_1_18_printmap.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,easyPrint"
          src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>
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

    L.kqmap.mapping.osmTileLayer({layerType: "normal"}).addTo(map);

    L.marker([30, 90])
      .bindPopup("<b>Hello world!</b><br />I am a popup.")
      .openPopup()
      .addTo(map);

    L.circle([30, 100], 500000, {
      color: 'red',
      fillColor: '#f03',
      fillOpacity: 0.5
    }).bindPopup("I am a circle.").addTo(map);

    L.polygon([
      [35, 110],
      [30, 120],
      [25, 117]
    ]).bindPopup("I am a polygon.").addTo(map);

    L.easyPrint({
      sizeModes: ['Current', 'A4Landscape', 'A4Portrait'],
      filename: 'myMap',
      exportOnly: true,
      hideControlContainer: true
    }).addTo(map);
  }
</script>
</body>
</html>
```

