# 2_3_7_canvasmarker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_7_canvasmarker.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,custom-layer"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>

    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../data/citys.js"></script>
    <style>
        .k-notification-info {
            background-color: rgba(0, 0, 0, 0.5);
            border: none;
            padding: 8px 12px;
        }

    </style>

<body onload="onload()">

<div id="map"></div>
<div id="notification"></div>

<script>
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [31.706759, 112.257511],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    var data = citys; // data loaded from city.js

    var resizeContainer = function () {
      var canvas = this.getContainer();
      var m = L.Browser.retina ? 2 : 1;

      var size = this._bounds.getSize();//resize

      var padding = this._padding;
      canvas.width = m * size.x;
      canvas.height = m * size.y;
      canvas.style.width = size.x + "px";
      canvas.style.height = size.y + "px";

      var ctx = canvas.getContext("2d");

      if (L.Browser.retina) {
        ctx.scale(m, m);
      }
      ctx.translate(padding.x, padding.y);

      ctx.clearRect(0, 0, canvas.width, canvas.height);

      return ctx;
    };

    var canvasLayer = L.customLayer({
      container: document.createElement("canvas"),
      padding: 0.1,
      zooms: [0, 18],
      opacity: 1,
      visible: true,
      zIndex: 120,
      alwaysRender: true
    });

    var notification = $("#notification").kendoNotification({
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

    canvasLayer.on("layer-render", function () {
      console.log("layer-render");

      var ctx = resizeContainer.bind(this)();
      ctx.fillStyle = "rgba(255,116,0, 0.5)";

      var bounds = map.getBounds();

      for (var i = 0; i < data.length; i++) {
        var d = data[i].latlng;

        for (var j = 0; j < 5; ++j) {
          var dx = Math.random();
          var dy = Math.random();

          if (bounds.contains([d[0] + dx, d[1] + dy])) {
            var dot = map.latLngToContainerPoint([d[0], d[1]]);
            ctx.beginPath();
            ctx.arc(dot.x, dot.y, 3, 0, Math.PI * 2);
            ctx.fill();
            ctx.closePath();
          }
        }
      }

      setTimeout(function () {
        notification.show({
          message: "16000个点已经渲染完毕"
        }, "info");
      }, 500);
    });

    canvasLayer.addTo(map);
  }
</script>

</body>
</html>
```

