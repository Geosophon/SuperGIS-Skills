# 2_3_3_picturemarker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_3_picturemarker.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,leaflet.markercluster"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>

    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../data/markerdata.js"></script>
    <style>
        .leaflet-marker-photo {
            border: 2px solid #fff;
            box-shadow: 3px 3px 10px #888;
        }

        .leaflet-marker-photo div {
            width: 100%;
            height: 100%;
            background-size: cover;
            background-position: center center;
            background-repeat: no-repeat;
        }

        .leaflet-marker-photo b {
            position: absolute;
            top: -7px;
            right: -11px;
            color: #555;
            background-color: #fff;
            border-radius: 12px;
            height: 12px;
            min-width: 12px;
            line-height: 12px;
            text-align: center;
            padding: 2px;
            box-shadow: 0 0px 8px rgba(0, 0, 0, 0.6);
        }

    </style>

<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">

  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [31.706759, 112.257511],
      zoom: 16,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    var iconSize = [40, 40];
    var className = "leaflet-marker-photo";

    var resultLayer = L.markerClusterGroup({
      spiderfyOnMaxZoom: false,
      //设置为true时显示聚类所占据的范围
      showCoverageOnHover: false,
      //设置为true时会向低一级聚类缩放
      zoomToBoundsOnClick: false,

      iconCreateFunction: function (cluster) {
        return L.divIcon({
          className: className,
          iconSize: iconSize,
          html: '<div style="background-image: url(./../images/thumb.jpg)";></div>' + '<b>' + cluster._childCount + '</b>'
        });
      }
    });

    features.map(function (feature, i) {
      var tips = "第" + (i + 1) + "张照片";
      var icon = L.divIcon({
        className: className,
        iconSize: iconSize,
        html: '<div title="' + tips + '" style="background-image: url(./../images/thumb.jpg)";></div>',
      });

      resultLayer.addLayer(L.marker([feature.lat, feature.lon], {icon: icon})
          .bindPopup('<div style="width:250px;text-align: center;"><h4>' + tips + '</h4><img src="../images/landscapes.jpg"></div>'));
    });
    resultLayer.addTo(map);
  }

</script>

</body>
</html>
```

