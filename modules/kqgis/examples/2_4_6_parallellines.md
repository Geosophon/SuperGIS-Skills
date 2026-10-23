# 2_4_6_parallellines

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_6_parallellines.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,polyline-offset"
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
      center: [30.525, 114.28],
      zoom: 14,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec"}).addTo(map);

    var parallelLine = [[30.526549, 114.291159], [30.537345, 114.272084]];

    L.polyline(parallelLine, {
      color: '#97b318',
      weight: 18,
      opacity: 1
    }).addTo(map).bindPopup('鹦鹉洲长江大桥');

    L.polyline(parallelLine, {
      color: 'white',
      weight: 2,
      opacity: 1,
      dashArray: '30,8,5,8',
      offset: 7
    }).addTo(map);

    L.polyline(parallelLine, {
      color: 'yellow',
      weight: 1,
      opacity: 1,
      dashArray: '3,6',
      offset: -7
    }).addTo(map);

  }
</script>
</body>
</html>
```

