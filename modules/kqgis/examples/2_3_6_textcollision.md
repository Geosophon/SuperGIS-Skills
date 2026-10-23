# 2_3_6_textcollision

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_6_textcollision.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,label-text-collision"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <script src="../data/textcollisiondata.js"></script>
</head>

<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {

    var labelTextCollision = new L.LabelTextCollision({
      collisionFlg : true
    });

    // 初始化地图
    var map = L.map("map", {
      center: [35.895786, 139.749213],
      zoom: 10,
      zoomControl: false,
      renderer : labelTextCollision
    });

    L.kqmap.mapping.osmTileLayer({layerGroup: "normal"}).addTo(map);

    L.polyline([ [ 35.695786, 139.749213 ], [ 35.696786, 139.748213 ], [ 35.695786, 139.747213 ] ], {
      weight : 12,
      color : '#fe57a1',
      text : 'Leaflet.LabelTextCollision!!!!!!!!'
    }).addTo(map);

    var layers = L.featureGroup().addTo(map);

    for ( var index in data) {
      var d = data[index];
      var latlng = L.latLng(d[0], d[1]);
      var c = L.circleMarker(latlng, {
        radius : 5,
        text : latlng.toString()
      });
      layers.addLayer(c);
      if (index === '3000') {
        break;
      }
    }
  }
</script>

</body>
</html>
```

