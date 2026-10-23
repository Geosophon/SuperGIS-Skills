# 2_5_4_fansample

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_5_4_fansample.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,semicircle"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

    // 扇形
    function rangerings (latlng, options) {
      options = L.extend({
        count: 8,
        interval: 100000,
        direction: 0,
        spread: 120
      }, options);

      var layer = L.featureGroup();
      for (var i = 1; i <= options.count; i++) {
        L.semiCircle(latlng, {
          radius: i * options.interval,
          fill: false,
          color: '#000',
          weight: 1
        }).setDirection(options.direction, options.spread).addTo(layer);
      }
      return layer;
    }
    rangerings([30, 90]).addTo(map);

    // 饼状图
    function concentric (latlng, radius) {
      // red, should be a complete circle
      L.semiCircle(latlng, {
        radius: radius,
        fillColor: 'red',
        weight: 0,
        fillOpacity: 0.8
      }).addTo(map);
      L.semiCircle(latlng, {
        radius: radius,
        startAngle : 90,
        stopAngle : 250,
        fillColor: 'white',
        weight: 0,
        fillOpacity: .8
      }).addTo(map);
      L.semiCircle(latlng, {
        radius: radius,
        startAngle : -45,
        stopAngle : 45,
        fillColor: 'white',
        weight: 0,
        fillOpacity: .8
      }).addTo(map);
    }
    concentric([33, 110], 500000);

    // 扇形动画
    var dir = 270;
    var circle = L.semiCircle([33, 130], {
      radius: 500000,
      weight: 10,
      color: '#ff0',
      opacity: 1,
      fillOpacity: 0.9
    }).setDirection(dir, 270).addTo(map);
    var open, counter = 1;
    setInterval(function () {
      counter += 0.5;
      open = 358 - (1 + Math.sin(counter)) * 45;
      circle.setDirection(dir, open);
    }, 80);

    // Using {startAngle: x, stopAngle: y}
    var svg = L.svg();
    function fan_shaped (latlng, options) {
      return L.semiCircle(latlng, L.extend({
        radius: 100000,
        color: '#f03',
        opacity: 0.7,
        renderer: svg,
        weight: 2
      }, options));
    }
    for (var i = 1; i <= 16; i++) {
      angle = 60;
      fan_shaped([45, 80 + i * 3], {
        startAngle: angle + 15 * i,
        stopAngle: angle + 360 - (15 * i)
      }).addTo(map);
    }

    // Using SetDirection(x, 20)
    for (var i = 0; i <= 16; i++) {
      fan_shaped([20, 80 + i * 3], {color: '#03f',radius: 200000}).setDirection(i * 30, 60).addTo(map);
    }


  }
</script>
</body>
</html>
```

