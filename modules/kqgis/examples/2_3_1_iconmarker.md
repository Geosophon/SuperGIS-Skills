# 2_3_1_iconmarker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_1_iconmarker.html`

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
    <script src="../data/hotels.js"></script>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">

  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [31.706759, 112.257511],
      zoom: 16,
      zoomControl: false
    });

    var icon = L.icon({
      iconUrl: '../images/hotel.png',
      iconSize: [24, 24], // size of the icon
    });

    for (let i = 0; i < hotels.length; ++i) {
      let hotel = hotels[i];

      L.marker([hotel.lat, hotel.lon], {icon: icon}).addTo(map)
          .bindTooltip("<span style='font-size: 14px;'>第" + (i + 1) + "个旅馆</span>", {direction: "top", offset: L.point(0, -1)})
    }

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);
  }

</script>

</body>
</html>
```

