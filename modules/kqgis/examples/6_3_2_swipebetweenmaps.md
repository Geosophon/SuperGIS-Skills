# 6_3_2_swipebetweenmaps

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/6_3_2_swipebetweenmaps.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,leaflet.sidebyside"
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
        var map = L.map('map', {
            center: [30.543, 114.397],
            zoom: 2,
            attributionControl: false
        });

        // 添加天地图 矢量图层
        var vec = L.kqmap.mapping.tiandituTileLayer({
            layerType: "vec",
            attribution: null
        }).addTo(map);

        var img = L.kqmap.mapping.tiandituTileLayer({
            layerType: "img",
            attribution: null
        }).addTo(map);

        // 添加天地图 矢量注记图层
        L.kqmap.mapping.tiandituTileLayer({
            layerType: "cva",
            attribution: null
        }).addTo(map);

        L.control.sideBySide(vec, img).addTo(map);
    }
</script>
</body>
</html>
```

