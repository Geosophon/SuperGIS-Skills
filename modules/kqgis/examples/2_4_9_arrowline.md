# 2_4_9_arrowline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_9_arrowline.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,arrow-heads"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [32.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    // 箭头线
    L.polyline([[50, 80], [50, 120]]).arrowheads().addTo(map);
    L.polyline([[45, 80], [45, 120]]).arrowheads({
      yawn: 40
    }).addTo(map);
    L.polyline([[40, 80], [40, 120]]).arrowheads({
      yawn: 40,
      fill: true,
    }).addTo(map);
    L.polyline([[35, 80], [35, 120]]).arrowheads({
      yawn: 40,
      fill: true,
      color: 'black',
      fillColor: 'green'
    }).addTo(map);
    L.polyline([[30, 80], [30, 120]]).arrowheads({
      yawn: 40,
      frequency: 5
    }).addTo(map);
    L.polyline([[25, 80], [25, 120]]).arrowheads({
      yawn: 40,
      frequency: 5,
      size: "10%"
    }).addTo(map);
    L.polyline([[20, 80], [20, 120]]).arrowheads({
      yawn: 40,
      frequency: '20px',
      size: "10px"
    }).addTo(map);
    L.polyline([[15, 80], [15, 120]]).arrowheads({
      yawn: 40,
      frequency: '500000m',
    }).addTo(map);
  }
</script>
</body>
</html>
```

