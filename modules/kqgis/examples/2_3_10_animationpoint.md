# 2_3_10_animationpoint

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_3_10_animationpoint.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,smooth-marker-bouncing"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/3rd_libs/lodash/lodash.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script>
  function onload() {
    //  添加图层
    var map = L.map("map", {
      center: [48.847547, 2.351074],
      zoom: 13,
      zoomControl: false
    });

    L.kqmap.mapping.osmTileLayer({layerType: "normal"}).addTo(map);

    /* Limit to Paris area */
    var bounds = [[48.824384, 2.284298], [48.872054, 2.409782]];

    L.Marker.setBouncingOptions({
      bounceHeight: 40,
      bounceSpeed: 60
    });

    /* 20 normal markers */
    _.times(20, function () {
      var lat = _.random(bounds[0][0], bounds[1][0]);
      var lng = _.random(bounds[0][1], bounds[1][1]);
      L.marker([lat, lng])
        .setBouncingOptions({
          bounceHeight: 20
        })
        .bounce()
        .on('click', function () {
          this.toggleBouncing();
        }).addTo(map);
    });

    /* 5 unique markers */
    var UniqueIcon = L.Icon.extend({
      options: {
        iconUrl: '../images/animationpoint/unique.png',
        shadowUrl: '../images/animationpoint/unique-shadow.png',
        iconSize:     [33, 44],  // size of the icon
        shadowSize:   [38, 25],  // size of the shadow
        iconAnchor:   [17, 44],  // point of the icon which will correspond to marker's location
        shadowAnchor: [6, 25],   // the same for the shadow
        popupAnchor:  [0, -46],  // point from which the popup should open relative to the iconAnchor
      }
    });
    _.times(5, function () {
      var lat = _.random(bounds[0][0], bounds[1][0]);
      var lng = _.random(bounds[0][1], bounds[1][1]);
      L.marker([lat, lng], {
        icon: new UniqueIcon(),
        bouncingExclusif: true
      }).setBouncingOptions({
        exclusive: true,
        elastic: false
      }).bounce().on('click', function () {
        this.toggleBouncing();
      }).addTo(map);
    });

    /* 7 ball markers */
    var BallIcon = L.Icon.extend({
      options: {
        iconUrl: '../images/animationpoint/ball.png',
        shadowUrl: '../images/animationpoint/ball-shadow.png',
        iconSize:     [35, 36],  // size of the icon
        shadowSize:   [34, 10],  // size of the shadow
        iconAnchor:   [18, 36],  // point of the icon which will correspond to marker's location
        shadowAnchor: [18, 5],   // the same for the shadow
        popupAnchor:  [0, -46],  // point from which the popup should open relative to the iconAnchor
      }
    });
    _.times(7, function () {
      var lat = _.random(bounds[0][0], bounds[1][0]);
      var lng = _.random(bounds[0][1], bounds[1][1]);
      L.marker([lat, lng], {
        icon: new BallIcon()
      }).setBouncingOptions({
        bounceHeight: 40,
        contractHeight: 20,
        bounceSpeed: 60,
        contractSpeed: 30,
        shadowAngle: null
      }).bounce().on('click', function () {
        this.bounce(3);
      }).addTo(map);
    });

    /* Stop all bouncing markers on click on the map */
    map.on('click', function() {
      L.Marker.stopAllBouncingMarkers();
    });
  }
</script>

</body>
</html>
```

