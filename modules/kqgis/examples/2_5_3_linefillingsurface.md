# 2_5_3_linefillingsurface

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_5_3_linefillingsurface.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,fillPattern"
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
    <button id="add">填充线</button>
    <button id="delete">取消填充线</button>
</div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    var addButton = $("#add").kendoButton().data('kendoButton');
    var deleteButton = $("#delete").kendoButton({
      enable: false
    }).data('kendoButton');

    var fill = null;
    var poly1 = [[34, 101], [45, 101], [45, 121.9], [34, 121.9]];

    // 不填充
    L.polygon(poly1, {fill}).addTo(map);

    // 填充线
    $("#add").on("click", function () {
      var fillPolygon = L.polygon(poly1, {fill:'url(../images/fill.gif)'}).addTo(map);
      addButton.enable(false);
      deleteButton.enable(true);

      // 取消填充
      $("#delete").on("click", function () {
        map.removeLayer(fillPolygon);
        addButton.enable(true);
        deleteButton.enable(false);
      })
    });

    // 默认填充
    var poly2 = [[30, 100], [20.5, 100], [20.5, 120.9], [30, 120.9]];
    L.polygon(poly2, {}).addTo(map);

  }
</script>
</body>
</html>
```

