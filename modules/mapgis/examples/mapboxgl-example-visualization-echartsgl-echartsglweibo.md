# mapboxgl/example/visualization/echartsgl/echartsglweibo.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/echartsgl/echartsglweibo.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <title>微博签到图</title>
  <!--引入Echarts-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echarts.min-4.0.js"></script>
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echartsgl.min.js"></script>
  <!--引入Mapboxgl库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.js"></script>
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.css"/>
  <!-- 引入Mapboxgl语言库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl-plugins/mapbox-gl-language/dist/mapbox-gl-language.js"></script>
  <!--引入shapefile库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/shapefile/shapefile.js"></script>
  <!--示例公共样式-->
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
  <!--引入jquery-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/jquery/jquery-3.7.1.min.js"></script>
</head>
<style>
  #mapid {
    position: absolute;
    top: 0;
    bottom: 0;
    width: 100%;
  }
</style>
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
    myChart.showLoading();
    $.getJSON('http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/weibo/data.json', function (weiboData) {
      myChart.hideLoading();
      weiboData = weiboData.map(function (serieData, idx) {
        var px = serieData[0] / 1000;
        var py = serieData[1] / 1000;
        var res = [
          [px, py, 1]
        ];

        for (var i = 2; i < serieData.length; i += 2) {
          var dx = serieData[i] / 1000;
          var dy = serieData[i + 1] / 1000;
          var x = px + dx;
          var y = py + dy;
          res.push([x.toFixed(2), y.toFixed(2), 1]);

          px = x;
          py = y;
        }
        return res;
      });

      myChart.setOption({
        mapbox: {
          center: [104.114129, 37.550339],
          zoom: 3,
          pitch: 10,
          bearing: 0,
          style: 'mapbox://styles/mapbox/dark-v9',
          postEffect: {
            enable: true
          },
          light: {
            main: {
              intensity: 2,
              shadow: false,
              shadowQuality: 'high'
            },
            ambient: {
              intensity: 0.
            }
          }
        },
        series: [{
          name: '弱',
          type: 'scatter3D',
          coordinateSystem: 'mapbox',
          symbolSize: 1,
          itemStyle: {
            shadowBlur: 2,
            shadowColor: 'rgba(37, 140, 249, 0.8)',
            color: 'rgba(37, 140, 249, 0.8)'
          },
          data: weiboData[0]
        }, {
          name: '中',
          type: 'scatter3D',
          coordinateSystem: 'mapbox',
          symbolSize: 1,
          itemStyle: {
            shadowBlur: 2,
            shadowColor: 'rgba(14, 241, 242, 0.8)',
            color: 'rgba(14, 241, 242, 0.8)'
          },
          data: weiboData[1]
        }, {
          name: '强',
          type: 'scatter3D',
          coordinateSystem: 'mapbox',
          symbolSize: 1,
          itemStyle: {
            shadowBlur: 2,
            shadowColor: 'rgba(255, 255, 255, 0.8)',
            color: 'rgba(255, 255, 255, 0.8)'
          },
          data: weiboData[2]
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
    });
    window.addEventListener('keydown', function () {
      myChart.dispatchAction({
        type: 'lines3DToggleEffect',
        seriesIndex: 0
      });
    });
  </script>
</body>

</html>
```
