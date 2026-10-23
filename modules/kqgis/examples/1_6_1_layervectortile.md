# 1_6_1_layervectortile

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_6_1_layervectortile.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/3rd_libs/mapbox-gl/mapbox-gl.js"></script>
  <link href="../libs/kqwebclient/leaflet/3rd_libs/mapbox-gl/mapbox-gl.min.css" rel="stylesheet">
  <script src="../js/demo_setting.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>
</head>

<body onload="onload()">
<div id="map" style="position:absolute;left:0px;right:0px;width:100%;height:100%;"></div>

<script>
  function onload() {
    // 初始化地图
    var map = L.map('map', {
      center: [40.02242881480807, 116.9984485747423],
      zoom: 7
    });

    // 添加智图 矢量图层 蓝黑版
    L.kqmap.mapping.geoqTileLayer({
      layerType: "ChinaOnlineStreetPurplishBlue"
    }).addTo(map);

    let options = {
      style: service_ip_local + '/testdata/jingjin_mvt/style.json'
    };
    let vectorTile = new L.kqmap.mapping.LayerVectorTile(options);
    vectorTile.addTo(map);
  }

</script>
</body>

</html>
```

