# 2_1_9_layerswitch

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_1_9_layerswitch.html`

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
</head>
<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    // 添加天地图 矢量图层
    var vec = L.kqmap.mapping.tiandituTileLayer({
      layerType: "vec",
      attribution: null
    });

    // 添加天地图 影像图层
    var img = L.kqmap.mapping.tiandituTileLayer({
      layerType: "img",
      attribution: null
    });

    // 添加天地图 地形晕染图层
    var ter = L.kqmap.mapping.tiandituTileLayer({
      layerType: "ter",
      attribution: null
    });

    // 添加天地图 中文注记图层
    var cva = L.kqmap.mapping.tiandituTileLayer({
      layerType: "cva",
      attribution: null
    });

    // 添加天地图 英文注记图层
    var eia = L.kqmap.mapping.tiandituTileLayer({
      layerType: "eia",
      attribution: null
    });

    var baseMaps = {
      "矢量图层": vec,
      "影像图层": img,
      "地形晕染图层": ter
    };

    var overlays = {
      "中文注记图层": cva,
      "英文注记图层": eia
    };

    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 2,
      zoomControl: false,
      attributionControl: false,
      layers: [vec, cva]
    });

    L.control.layers(baseMaps, overlays).addTo(map).setPosition("topleft");
  }
</script>
</body>
</html>
```

