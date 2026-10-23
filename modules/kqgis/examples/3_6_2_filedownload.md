# 3_6_2_filedownload

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_6_2_filedownload.html`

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
        #maptools #import {
            width: 110px;
            box-shadow: 2px 2px 2px #888888;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="maptools">
    <button id="download">文件下载</button>
</div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    let map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });
    L.kqmap.mapping.gaodeTileLayer({layerType: "vec",}).addTo(map);

    // 初始化kendo容器
    $("#download").kendoButton().data("kendoButton");
    var notification  = $("#notification").kendoNotification({
      position: {
        pinned: true,
        bottom: 12,
        right: 12
      },
      autoHideAfter: 2000,
      stacking: "up",
      templates: [{
        type: "info",
        template: `<div>#= message #</div>`
      }]
    }).data("kendoNotification");

    // 文件下载
    $("#download").on("click", function () {
      var url = "../data";
      var file_name = "china.json";
      var download_url = url + '/' + file_name;

      KQCommon.CommonTools.downloadFromUrl(download_url, file_name);
    });

  }
</script>
</body>
</html>
```

