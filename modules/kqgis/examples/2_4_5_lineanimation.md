# 2_4_5_lineanimation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_5_lineanimation.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,motion"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <script src="../data/route.js"></script>
</head>
<body onload="onload()">

<div id="map"></div>

<script>

  function onload() {
    //  添加图层
    var map = L.map("map", {
      center: [48.847547, 50.351074],
      zoom: 3,
      zoomControl: false
    });

    L.kqmap.mapping.osmTileLayer({layerType: "normal"}).addTo(map);

    // 点图标
    var Icon = L.icon({
      iconUrl: '../images/bike.png',
      iconSize: [25, 40],
      iconAnchor: [12.5, 40],
    });

    L.motion.polyline(route, {
      color: 'yellowgreen'
    }, {
      auto: true,
      duration: 15000,
    }, {
      showMarker: true,
      icon: Icon
    }).addTo(map).bindPopup('<div style="width:250px;text-align: center;"><h4>环球骑行路线</h4><img src="../images/bike.jpg" alt=""></div>');
  }

</script>

</body>
</html>
```

