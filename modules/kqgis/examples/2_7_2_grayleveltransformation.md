# 2_7_2_grayleveltransformation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_7_2_grayleveltransformation.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="TileLayer.Grayscale,leaflet.easybutton,fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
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
    #maptools #add {
        width: 70px;
        box-shadow: 2px 2px 2px #888888;
    }
    #maptools #delete {
        width: 100px;
        box-shadow: 2px 2px 2px #888888;
    }
  </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="maptools">
    <button id="add">灰度转换</button>
    <button id="delete">取消灰度转换</button>
</div>

<script>

  function onload() {
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.osmTileLayer({layerType: "humanitarian",}).addTo(map);

    // 初始化kendo容器
    var addButton = $("#add").kendoButton().data("kendoButton");
    var deleteButton = $("#delete").kendoButton({
      enable: false
    }).data("kendoButton");

    var grayLayer = L.tileLayer.grayscale("https://tile-{s}.openstreetmap.fr/hot/{z}/{x}/{y}.png")

    $("#add").on("click", function () {
      grayLayer.addTo(map);
      addButton.enable(false);
      deleteButton.enable(true);
    });

    $("#delete").on("click", function () {
      map.removeLayer(grayLayer);
      addButton.enable(true);
      deleteButton.enable(false);
    });
  }


</script>

</body>
</html>
```

