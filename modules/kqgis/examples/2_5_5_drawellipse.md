# 2_5_5_drawellipse

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_5_5_drawellipse.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,ellipse"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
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
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    L.ellipse([35.505, 104], [500000, 200000], 0, {
      color: 'green',
      fillColor: 'green',
      fillOpacity: 0.5
    }).addTo(map);

    L.ellipse([35.508, 114], [250000, 300000], 45, {
      color: 'blue',
      fillColor: 'blue',
      fillOpacity: 0.5
    }).addTo(map);

    L.ellipse([35.505, 124], [900000, 150000], 90, {
      color: 'yellow',
      fillColor: 'yellow',
      fillOpacity: 0.5
    }).addTo(map);

    L.ellipse([35.508, 90], [750000, 400000], 135, {
      color: 'red',
      fillColor: 'red',
      fillOpacity: 0.5
    }).addTo(map);

  }
</script>
</body>
</html>
```

