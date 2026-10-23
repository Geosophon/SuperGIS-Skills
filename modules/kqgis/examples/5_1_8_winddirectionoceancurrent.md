# 5_1_8_winddirectionoceancurrent

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_1_8_winddirectionoceancurrent.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,mousecoordinate"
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
    center: [-18, 150],
    zoom: 5,
    zoomControl: false,
    fadeAnimation: false,
    maxBoundsViscosity: 1.0,
  });

  L.kqmap.mapping.tiandituTileLayer({layerType: "img"}).addTo(map);
  L.kqmap.mapping.tiandituTileLayer({layerType: "cia"}).addTo(map);

  // GPS 控件
  L.control.mouseCoordinate({gpsLong: true}).addTo(map).setPosition("topright");

  // 切换图层控件
  var switchControl = L.control.layers().addTo(map).setPosition("topleft");

  $.getJSON("../data/winddirection_oceancurrent_data/wind-gbr.json", function(data) {
    var velocityLayer = L.kqmap.mapping.velocityLayer({
      data: data,
      type: "wind"
    });
    switchControl.addOverlay(velocityLayer, "大堡礁风向");
  });

  $.getJSON("../data/winddirection_oceancurrent_data/water-gbr.json", function(data) {
    var velocityLayer = L.kqmap.mapping.velocityLayer({
      data: data,
      type: "water"
    });
    switchControl.addOverlay(velocityLayer, "大堡礁洋流");
  });

  $.getJSON("../data/winddirection_oceancurrent_data/water-gbr.json", function(data) {
    var velocityLayer = L.kqmap.mapping.velocityLayer({
      data: data,
      type: "water",
      colorScale: ["#d6eef8", "#30c255", "#c70b37"]
    });
    switchControl.addOverlay(velocityLayer, "大堡礁洋流(自定义颜色)");
  });

  $.getJSON("../data/winddirection_oceancurrent_data/wind-global.json", function(data) {
    var velocityLayer = L.kqmap.mapping.velocityLayer({
      data: data,
      type: "wind"
    });
    switchControl.addOverlay(velocityLayer, "全球风向");
  });

  $.getJSON("../data/winddirection_oceancurrent_data/wind-global.json", function(data) {
    var velocityLayer = L.kqmap.mapping.velocityLayer({
      data: data,
      type: "wind",
      colorScale: ["#1567af"]
    });
    switchControl.addOverlay(velocityLayer, "全球风向(自定义颜色)");
  });

}
</script>
</body>
</html>
```

