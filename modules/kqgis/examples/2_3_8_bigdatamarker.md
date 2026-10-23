# 2_3_8_bigdatamarker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_8_bigdatamarker.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,canvas-markers"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>

    <style>
        .k-notification-info {
            background-color: rgba(0, 0, 0, 0.5);
            border: none;
            padding: 8px 12px;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="notification"></div>

<script>
  function onload() {
    //  添加图层
    var map = L.map("map", {
      center: [59.9578,30.2987],
      zoom: 10,
      zoomControl: false
    });

    L.kqmap.mapping.osmTileLayer({layerType: "normal"}).addTo(map);

    var ciLayer = L.canvasIconLayer({}).addTo(map);

    var icon = L.icon({
      iconUrl: '../images/purple.png',
      iconSize: [20, 18],
      iconAnchor: [10, 9]
    });

    var markers = [];
    for (var i = 0; i < 10000; i++) {
      var marker = L.marker([58.5578 + Math.random()*1.8, 29.0087 + Math.random()*3.6], {icon: icon}).bindPopup("I Am "+i);
      markers.push(marker);
    }
    ciLayer.addLayers(markers);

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
      }
      ]

    }).data("kendoNotification");

    setTimeout(function () {
      notification.show({
        message: "10000个点已经渲染完毕"
      }, "info");
    }, 500);
  }
</script>

</body>
</html>
```

