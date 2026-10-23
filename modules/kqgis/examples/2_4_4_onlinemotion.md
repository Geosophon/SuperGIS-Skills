# 2_4_4_onlinemotion

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_4_4_onlinemotion.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,marker-slide"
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
      center: [34.543, 104.397],
      zoom: 5,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    var latlng1 = [[29.65, 91.13], [30.67, 104.07], [23.13, 113.27], [26.08, 119.30]];
    var latlng2 = [[43.82, 87.62], [34.27, 108.93], [30.60, 114.30], [31.23, 121.47]];

    // 初始化线
    L.polyline(latlng1, {color: 'yellowgreen'}).addTo(map);
    L.polyline(latlng2, {color: 'orange'}).addTo(map);

    // 点图标
    var Icon = L.icon({
      iconUrl: '../images/bike.png',
      iconSize: [25, 40],
      iconAnchor: [12.5, 40],
    });

    // 第一条点运动轨迹
    setTimeout(function () {
      var marker1_1 = L.marker([29.65, 91.13], {icon: Icon}).addTo(map);
      marker1_1.slideTo([30.67, 104.07], {duration: 1000});
      setTimeout(function () {
        map.removeLayer(marker1_1);
      }, 1500);
    }, 0);
    setTimeout(function () {
      var marker1_2 = L.marker([30.67, 104.07], {icon: Icon}).addTo(map);
      marker1_2.slideTo([23.13, 113.27], {duration: 2000});
      setTimeout(function () {
        map.removeLayer(marker1_2);
      }, 2500);
    }, 1500);
    setTimeout(function () {
      var marker1_3 = L.marker([23.13, 113.27], {icon: Icon}).addTo(map);
      marker1_3.slideTo([26.08, 119.30], {duration: 1000});
    }, 4000);

    // 第二条点运动轨迹
    setTimeout(function () {
      var marker2_1 = L.marker([43.82, 87.62], {icon: Icon}).addTo(map);
      marker2_1.slideTo([34.27, 108.93], {duration: 3000});
      setTimeout(function () {
        map.removeLayer(marker2_1);
      },3500);
    }, 0);
    setTimeout(function () {
      var marker2_2 = L.marker([34.27, 108.93], {icon: Icon}).addTo(map);
      marker2_2.slideTo([30.60, 114.30], {duration: 2000});
      setTimeout(function () {
        map.removeLayer(marker2_2);
      },2500);
    },3500);
    setTimeout(function () {
      var marker2_3 = L.marker([30.60, 114.30], {icon: Icon}).addTo(map);
      marker2_3.slideTo([31.23, 121.47], {duration: 3000});
    },6000);

  }

</script>

</body>
</html>
```

