# 2_5_6_frontsidemask

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_5_6_frontsidemask.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,mask-canvas"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <style>
        #maptools {
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            font-size: 12px;
            z-index: 99999;
        }

        #maptools .k-button {
            width: 80px;
            box-shadow: 2px 2px 2px #888888;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="maptools">
    <button id="add">添加遮罩</button>
    <button id="delete">取消遮罩</button>
</div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.osmTileLayer({layerGroup: "normal"}).addTo(map);

    var coverageLayer = new L.GridLayer.MaskCanvas({
      opacity: 0.5,
      radius: 70,
      useAbsoluteRadius: true
    });

    var addMask = $("#add").kendoButton().data('kendoButton');
    var deleteMask = $("#delete").kendoButton({
      enable: false
    }).data('kendoButton');

    $("#add").on("click", function () {
      coverageLayer.setData([]);
      map.addLayer(coverageLayer);

      addMask.enable(false);
      deleteMask.enable(true);
    });

    $("#delete").on("click", function () {
      map.removeLayer(coverageLayer);

      addMask.enable(true);
      deleteMask.enable(false);
    })

  }
</script>
</body>
</html>
```

