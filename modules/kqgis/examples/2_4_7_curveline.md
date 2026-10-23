# 2_4_7_curveline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_7_curveline.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,curve"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script>

  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 5,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    L.curve(['M',[30.14874640066278,104.106445312500002], 'Q',[31.67255514839676,106.303710937500004], [30.14874640066278,108.676757812500004], 'T',[29.866316729538674,115.0927734375]],
        {
          animate: 3000
        }).addTo(map);

    L.curve(['M',[36.86019101567027,104.047851562500004], 'Q',[40.48547354578499,106.818359375000004], [36.70973594407157,108.907226562500004], 'T',[36.6795944656402,115.0302734375]],
        {
          dashArray: '5', animate: {duration: 3000, iterations: Infinity}
        }).addTo(map);

  }

</script>

</body>
</html>
```

