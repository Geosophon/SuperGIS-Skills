# 2_3_9_markercluster

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_9_markercluster.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.markercluster,leaflet.easybutton,fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <script src="../data/markerclusterdata.js"></script>
</head>
<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 7,
      zoomControl: false
    });

    // 添加天地图 矢量图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "vec",
    }).addTo(map);

    // 添加天地图 矢量注记图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "cva",
    }).addTo(map);

    resultLayer = L.markerClusterGroup({
      spiderfyOnMaxZoom: false,
      //设置为true时显示聚类所占据的范围
      showCoverageOnHover: false,
      //设置为true时会向低一级聚类缩放
      zoomToBoundsOnClick: false
    });

    result.features.map(function (feature) {
      var latLng = L.CRS.EPSG3857.unproject(L.point(feature.geometry.center));
      resultLayer.addLayer(L.marker(latLng));
    });

    resultLayer.addTo(map);
  }
</script>

</body>
</html>
```

