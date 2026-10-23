# 5_2_12_newyorktaxipoints

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_2_12_newyorktaxipoints.html`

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
      center: [40.765654, -73.931577],
      zoom: 11,
      zoomControl: false,
    });

    // 添加google地图 影像
    L.kqmap.mapping.mapboxTileLayer({layerType: "dark"}).addTo(map);

    var option = {
      title: {
        top: '20px',
        text: '纽约出租车分布图',
        subtext: '140万点数据绘制',
        left: 'center',
        textStyle: {
          color: '#fff'
        },
        subtextStyle: {
          color: '#fff'
        }
      },
      series: [{
        type: 'scatter',
        progressive: 1e5,
        coordinateSystem: 'leaflet',
        symbolSize: 0.5,
        blendMode: 'lighter',
        large: true,
        itemStyle: {
          color: '#FF3300'
        },
        postEffect: {
          enable: true
        },
        silent: true,
        dimensions: ['lng', 'lat'],
        data: new Float32Array()
      }]
    };

    var echartsLayer = L.kqmap.overlay.echartsLayer(option).addTo(map);
    var CHUNK_COUNT = 19;

    function fetchData(idx) {
      if (idx >= CHUNK_COUNT) {
        return;
      }
      var dataURL = "../data/bigdata_nytaxi/data_" + idx + ".bin";
      var xhr = new XMLHttpRequest();
      xhr.open('GET', dataURL, true);
      xhr.responseType = 'arraybuffer';

      xhr.onload = function (e) {
        var rawData = new Float32Array(this.response);
        echartsLayer._ec
            .appendData({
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

