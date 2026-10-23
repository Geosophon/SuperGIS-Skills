# 2_2_1_basedraw

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_2_1_basedraw.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.draw,leaflet.easybutton,fontawesome"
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
      zoom: 2,
      zoomControl: false,
      attributionControl: false
    });

    // 添加天地图 矢量图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "vec",
      attribution: null
    }).addTo(map);

    // 添加天地图 矢量注记图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "cva",
      attribution: null
    }).addTo(map);

    // 创建一个绘制图层
    var editableLayers = new L.FeatureGroup();
    map.addLayer(editableLayers);

    // 绘制控件参数配置
    var options = {
      position: 'topleft',
      draw: {
        polyline: {}, // 线
        polygon: {}, // 面
        circle: {}, // 圆
        rectangle: {}, // 矩形
        marker: {}, // 标记点
        circlemarker: {}
      },
      edit: {
        featureGroup: editableLayers,
        remove: true
      }
    };

    // 创建并添加绘制控件
    var drawControl = new L.Control.Draw(options);
    map.addControl(drawControl);

    // 监听绘制事件
    map.on(L.Draw.Event.CREATED, function (e) {
      var type = e.layerType, layer = e.layer;
      editableLayers.addLayer(layer);
    });

  }
</script>
</body>
</html>
```

