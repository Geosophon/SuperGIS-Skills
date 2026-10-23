# mapboxgl/example/visualization/echartsgl/echartsgllines3d.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/echartsgl/echartsgllines3d.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <title>大数据演示</title>
  <!--引入Echarts-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echarts.min-4.0.js"></script>
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echartsgl.min.js"></script>
  <!--引入Mapboxgl库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.js"></script>
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.css"/>
  <!--引入shapefile库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/shapefile/shapefile.js"></script>
  <!--示例公共样式-->
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
  <!--引入jquery-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/jquery/jquery-3.7.1.min.js"></script>
  <style>
    #mapid {
      position: absolute;
      top: 0;
      bottom: 0;
      width: 100%;
    }
  </style>
</head>

<body>
  <div id="mapid"></div>
  <div id="mouse-position">
  </div>
  <script>
    var mousePosition = document.getElementById('mouse-position')
    //一定要去mapbox注册一个key,这个key会失效的
    mapboxgl.accessToken =
      'YOUR_TOKEN';
    var myChart = echarts.init(document.getElementById('mapid'), null, {
      devicePixelRatio: 1
    });

    refreshLines();

    function refreshLines() {
      myChart.showLoading();

      $.getJSON("http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/lines/lines.json", function (data) {

        myChart.hideLoading();

        function getAirportCoord(idx) {
          return [data.airports[idx][3], data.airports[idx][4]];
        }
        var routes = data.routes.map(function (airline) {
          return [
            getAirportCoord(airline[1]),
            getAirportCoord(airline[2])
          ];
        });

        myChart.setOption({
          mapbox: {
            center: [0, 51.5],
            zoom: 1,
            pitch: 10,
            altitudeScale: 5,
            style: 'mapbox://styles/mapbox/dark-v9',
            postEffect: {
              enable: true,
              bloom: {
                intensity: 0.4
              }
            }
          },
          series: [{
            type: 'lines3D',

            coordinateSystem: 'mapbox',

            effect: {
              show: true,
              trailWidth: 2,
              trailLength: 0.2
            },

            blendMode: 'lighter',

            lineStyle: {
              width: 0,
              color: 'rgb(50, 50, 150)',
              opacity: 0.2
            },

            data: routes
          }]
        });
        var mapbox = myChart.getModel().getComponent('mapbox3D').getMapbox();
        mapbox.addControl(new MapboxLanguage(), 'top-right'); //中文支持

        //注册鼠标移动事件
        mapbox.on('mousemove', function (e) {
          //经纬度坐标转web墨卡托
          const earthRad = 6378137.0;
          const x = e.lngLat.lng * Math.PI / 180 * earthRad;
          const a = e.lngLat.lat * Math.PI / 180;
          const y = earthRad / 2 * Math.log((1.0 + Math.sin(a)) / (1.0 - Math.sin(a)));
          mousePosition.innerHTML = "X轴：" + x.toFixed(2) + "，Y轴：" + y.toFixed(2);
        });
        window.addEventListener('keydown', function () {
          myChart.dispatchAction({
            type: 'lines3DToggleEffect',
            seriesIndex: 0
          });
        });
      });

    }
  </script>
</body>

</html>
```
