# 2_3_2_fontmarker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_2_fontmarker.html`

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
    <script src="../data/font.js"></script>
    <style>
        .my-div-icon {
            color: yellowgreen;
            font-weight: bold;
        }
    </style>
</head>

<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [32.38, 112.37],
      zoom: 14,
      zoomControl: false
    });

    // 文字点
    for (let i = 0; i < fontMarkers.length; ++i) {
      var font = fontMarkers[i];

      var icon = L.divIcon({
        html: '第' + (i + 1) + '个文字点',
        className: 'my-div-icon',
        iconSize: 75
      });

      L.marker([font.lat, font.lon], {icon: icon}).addTo(map)
        .bindTooltip("<span style='font-size: 14px;'>第" + (i + 1) + "个文字点</span>", {direction: "top", offset: L.point(0, -30)})
    }

    // 字体图标点
    for (let i = 0; i < fontAwesomeMarkers.length; ++i) {
      let fontAwesome = fontAwesomeMarkers[i];

      var icon = L.divIcon({
        html: `<i class="fa fa-car fa-lg"></i>`,
        className: 'my-div-icon',
        iconSize: 75
      });

      L.marker([fontAwesome.lat, fontAwesome.lon], {icon: icon}).addTo(map)
        .bindTooltip("<span style='font-size: 14px;'>第" + (i + 1) + "个字体图标点</span>", {direction: "top", offset: L.point(-30, -30)})
    }

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);
  }
</script>

</body>
</html>
```

