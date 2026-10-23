# 2_1_11_baidustreet

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_1_11_baidustreet.html`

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

    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script type="text/javascript" src="//api.map.baidu.com/api?v=3.0&ak=YOUR_TOKEN"></script>

    <style>

        html,
        body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
        }

        #map {
            width: 50%;
            height: 100%;
            padding: 0;
            margin: 0;
            overflow: hidden;
            position: relative;
        }

        #panorama {
            font-size: 20px;
            width: 50%;
            height: 100%;
            position: absolute;
            top: 0;
            right: 0;
        }

        #enter-street-container,
        #exit-street-container {
            overflow: hidden;
            position: absolute;
            right: 80px;
            top: 0px;
            z-index: 1900;
            visibility: visible;
        }

        #enter-street,
        #exit-street {
            margin: 6px;
            width: 80px;
            height: 34px;
            font-size: 13px;
            box-shadow: 2px 2px 2px #888888;
        }

    </style>

</head>
<body onload="onload()">

<div id="map">
    <div id="enter-street-container">
        <button id="enter-street" style="display: none">进入街景</button>
    </div>
</div>

<div id="panorama">
    <div id="exit-street-container">
        <button id="exit-street" style="display: none">退出街景</button>
    </div>
</div>

<script type="text/javascript">
  function onload() {

    // 初始化地图
    map = L.map('map', {
      center: [30.5530, 114.3996],
      zoom: 13,
      zoomControl: false,
      doubleClickZoom: false,         // 双击不缩放地图
    });

    // 设置光标为十字
    $('#map').css('cursor', 'crosshair');

    // 添加天地图
    L.kqmap.mapping.tiandituTileLayer({layerType: "vec"}).addTo(map);
    L.kqmap.mapping.tiandituTileLayer({layerType: "cva"}).addTo(map);

    // 进入街景
    $("#enter-street").kendoButton({
      click: function () {
        $("#map").css("width", "50%");
        $("#panorama").css("width", "50%");
        $('#map').css('cursor', 'crosshair');
        map.invalidateSize();
        marker.addTo(map);

        $("#enter-street").css("display", "none");
        $("#exit-street").css("display", "block");

        setTimeout(function () {
          showPanorama(map.getCenter());
        }, 0);
      }
    }).data("kendoButton");

    // 退出街景模式
    $("#exit-street").css("display", "block").kendoButton({
      click: function () {
        $("#map").css("width", "100%");
        $("#panorama").css("width", "0");
        $('#map').css('cursor', '');

        map.invalidateSize();
        marker.remove();

        $("#enter-street").css("display", "block");
        $("#exit-street").css("display", "none");
      }
    }).data("kendoButton");

    // 初始化marker
    var icon = L.icon({
      iconUrl: '../data/images/streetimg.png',
      iconSize: [24, 36],
      iconAnchor: [12, 38],
    });
    var marker = L.marker([0, 0], {icon: icon}).addTo(map);

    // 初始化街景模块
    var panorama = new BMap.Panorama('panorama');

    // 展示街景
    showPanorama(L.latLng(30.5530, 114.3996));

    map.on('click', function (e) {
      showPanorama(e.latlng);
    });

    // 展示街景
    function showPanorama(latlng) {
      marker.setLatLng(latlng);

      // 初始化坐标转换器
      var convertor = new BMap.Convertor();
      var ggPoint = new BMap.Point(latlng.lng, latlng.lat);
      var pointArr = [ggPoint];

      convertor.translate(pointArr, 1, 5, function (data) {
        panorama.setPosition(new BMap.Point(data.points[0].lng, data.points[0].lat));
        panorama.setPov({heading: -40, pitch: 6});
      });
    }
  }
</script>
</body>
</html>
```

