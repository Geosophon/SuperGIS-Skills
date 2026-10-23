# 1_4_2_picturetransform

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_4_2_picturetransform.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,imagetransform"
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

    #maptools .k-dropdown {
      width: 170px;
      box-shadow: 2px 2px 2px #888888;
    }
  </style>
</head>
<body onload="onload()">
<div id="map"></div>
<script>
  var map, layergroup;

  function onload() {
    // 初始化地图
    map = L.map('map', {
      center: [39.918673, 116.397271],
      zoom: 16,
      zoomControl: false
    });

    layergroup = L.layerGroup();
    layergroup.addTo(map);

    L.kqmap.mapping.gaodeTileLayer({layerType: "vec"}).addTo(map);

    // TopLeft, TopRight, BottomRight, BottomLeft
    var anchors = [[39.922904, 116.391606], [39.923264, 116.402013], [39.913308, 116.402442], [39.912929, 116.392057]];
    var clipCoords = anchors;
    var image = L.imageTransform('../images/gugong.jpg', anchors).addTo(map);
    var externalPolygon = L.polygon(anchors, {fill: false}).addTo(map);

    var updateAnchors = function () {
      var anchors = anchorMarkers.map(function (marker) {
        return marker.getLatLng();
      })
      image.setAnchors(anchors);
      externalPolygon.setLatLngs(anchors);
      clipPolygon.setLatLngs(image.getClip());
    }

    var anchorMarkers = anchors.map(function (anchor) {
      return L.marker(anchor, {draggable: true}).addTo(map).on('drag', updateAnchors);
    })
  }
</script>
</body>
</html>
```

