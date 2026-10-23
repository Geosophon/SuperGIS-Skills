# openlayers/example/client-analysis/bezierspline.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/openlayers/example/client-analysis/bezierspline.htm`

## 页面

```html
<!DOCTYPE html>
<html>

<head>
  <meta charset='utf-8' />
  <title>Measure distances</title>
  <meta name='viewport' content='initial-scale=1,maximum-scale=1,user-scalable=no' />
  <script include="geohash,geojson,turf,jquery" src="./static/libs/include-leaflet-local.js"></script>
  <style>
    body {
      margin: 0;
      padding: 0;
    }

    #map {
      position: absolute;
      top: 0;
      bottom: 0;
      width: 100%;
    }
  </style>
</head>

<body>

  <div id='map'></div>

  <script>
    var map = L.map('map').setView([18.427501, -76.091308], 7);
    var geojson, line;

    initMap();
    loadData();
    excuteBezier();
    updateView();

    function initMap() {
      L.tileLayer('https://api.tiles.mapbox.com/v4/{id}/{z}/{x}/{y}.png?access_token=' +
        'YOUR_TOKEN', {
          attribution: '<a href="#">MapGIS</a>',
          maxZoom: 18,
          id: 'mapbox.light'
        }).addTo(map);
    }

    function loadData() {
      line = turf.lineString([
        [-76.091308, 18.427501],
        [-76.695556, 18.729501],
        [-76.552734, 19.40443],
        [-74.61914, 19.134789],
        [-73.652343, 20.07657],
        [-73.157958, 20.210656]
      ]);
    }

    function excuteBezier() {
      geojson = turf.bezierSpline(line);
    }

    function updateView() {
      L.geoJson(line, {
        style: {
          "color": "#ff0000",
          "weight": 2
        }
      }).addTo(map);
      L.geoJson(geojson).addTo(map);
    }
  </script>

</body>

</html>
```
