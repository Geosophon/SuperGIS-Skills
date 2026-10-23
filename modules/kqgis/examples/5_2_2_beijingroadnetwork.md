# 5_2_2_beijingroadnetwork

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_2_2_beijingroadnetwork.html`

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
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
    function onload() {

      // 初始化地图
      var map = L.map('map', {
        center: [39.90, 116.40],
        zoom: 11,
        zoomControl: false,
      });

      // 添加智图 矢量图层 午夜蓝
      L.kqmap.mapping.geoqTileLayer({
        layerType: "ChinaOnlineStreetPurplishBlue",
      }).addTo(map);

      option = {
        progressive: 20000,
        title: {
          top: '10px',
          text: "北京道路网络图",
          subtext: "130万点数据绘制",
          left: 'center',
          textStyle: {
            color: '#fff'
          },
          subtextStyle: {
            color: '#fff'
          }
        },
        series: [{
          type: 'lines',
          blendMode: 'lighter',
          coordinateSystem: 'leaflet',
          dimensions: ['value'],
          data: new Float64Array(),
          polyline: true,
          large: true,
          lineStyle: {
            color: 'orange',
            width: 1,
            opacity: 0.3
          }
        }]
      };

      var echartsLayer = L.kqmap.overlay.echartsLayer(option).addTo(map);
      var CHUNK_COUNT = 19;

      function fetchData(idx) {
        if (idx > CHUNK_COUNT) {
          return;
        }
        var dataURL = "../data/roads_network_data/data_" + idx + ".bin";
        var xhr = new XMLHttpRequest();
        xhr.open('GET', dataURL, true);
        xhr.responseType = 'arraybuffer';

        xhr.onload = function (e) {
          var rawData = new Float32Array(this.response);
          echartsLayer._ec.appendData({
            seriesIndex: 0,
            data: rawData
          });

          fetchData(idx + 1);
        };

        xhr.send();
      }
      fetchData(0);
    }

</script>
</body>
</html>
```

