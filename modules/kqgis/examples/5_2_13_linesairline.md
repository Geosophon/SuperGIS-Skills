# 5_2_13_linesairline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_2_13_linesairline.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="echarts"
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
    var map = L.map('map', {
      center: [39.90, 10.40],
      zoom: 3,
      zoomControl: false,
    });

    // 添加智图 矢量图层 午夜蓝
    L.kqmap.mapping.geoqTileLayer({
      layerType: "ChinaOnlineStreetPurplishBlue",
    }).addTo(map);

    $.get('../data/flights.json', function (data) {

      function getAirportCoord(idx) {
        return [data.airports[idx][3], data.airports[idx][4]];
      }

      var routes = data.routes.map(function (airline) {
        return [
          getAirportCoord(airline[1]),
          getAirportCoord(airline[2])
        ];
      });

      option = {
        title: {
          top: "20px",
          text: '世界飞机航线图',
          left: 'center',
          textStyle: {
            color: 'white'
          }
        },
        tooltip: {
          formatter: function (param) {
            var route = data.routes[param.dataIndex];
            return data.airports[route[1]][1] + ' > ' + data.airports[route[2]][1];
          }
        },

        series: [{
          type: 'lines',
          coordinateSystem: 'leaflet',
          data: routes,
          large: true,
          largeThreshold: 100,
          lineStyle: {
            normal: {
              opacity: 0.05,
              width: 0.5,
              curveness: 0.3
            }
          },
          // 设置混合模式为叠加
          blendMode: 'lighter'
        }]
      };

      L.kqmap.overlay.echartsLayer(option).addTo(map);
    });

  }
</script>
</body>
</html>
```

