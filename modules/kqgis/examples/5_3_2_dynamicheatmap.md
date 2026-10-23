# 5_3_2_dynamicheatmap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_2_dynamicheatmap.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <script>
    window.lib_path = '../libs/kqwebclient/leaflet/3rd_libs';
  </script>
  <script type="text/javascript" include="mapv" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css" />
</head>

<body onload="onload()">
  <div id="map"></div>

  <script type="text/javascript">
    function onload() {

      //限制地图可视范围
      var corner1 = L.latLng(90, -170),
        corner2 = L.latLng(-90, 190),
        bounds = L.latLngBounds(corner1, corner2);

      // 初始化地图
      var map = L.map('map', {
        center: [39.9, 116.4],
        zoom: 4,
        minZoom: 2,
        zoomControl: false,
        maxBounds: bounds
      });

      // 添加智图 矢量图层 午夜蓝
      L.kqmap.mapping
        .geoqTileLayer({
          layerType: 'ChinaOnlineStreetPurplishBlue',
          minZoom: 2,
        })
        .addTo(map);

      var randomCount = 1000;
      var data = [];
      var citys = [
        '北京',
        '天津',
        '上海',
        '重庆',
        '石家庄',
        '太原',
        '呼和浩特',
        '哈尔滨',
        '长春',
        '沈阳',
        '济南',
        '南京',
        '合肥',
        '杭州',
        '南昌',
        '福州',
        '郑州',
        '武汉',
        '长沙',
        '广州',
        '南宁',
        '西安',
        '银川',
        '兰州',
        '西宁',
        '乌鲁木齐',
        '成都',
        '贵阳',
        '昆明',
        '拉萨',
        '海口',
      ];

      // 构造数据
      while (randomCount--) {
        var cityCenter = mapv.utilCityCenter.getCenterByCityName(
          citys[parseInt(Math.random() * citys.length)]
        );
        data.push({
          geometry: {
            type: 'Point',
            coordinates: [
              cityCenter.lng - 2 + Math.random() * 4,
              cityCenter.lat - 2 + Math.random() * 4,
            ],
          },
          count: 30 * Math.random(),
          time: 100 * Math.random()
        });
      }

      //动态热力图层
      var dataSet = new mapv.DataSet(data);
      var options = {
        max: 30, // 设置显示的权重最大值
        size: 10, // 半径大小
        gradient: { // 显示的颜色渐变范围
          '0': 'blue',
          '0.6': 'cyan',
          '0.7': 'lime',
          '0.8': 'yellow',
          '1.0': 'red'
        },
        animation: {
          type: 'time',// 按时间展示动画
          stepsRange: {// 动画时间范围,time字段中值
            start: 0,
            end: 100
          },
          trails: 10,// 时间动画的拖尾大小
          duration: 4,// 单个动画的时间，单位秒

        },
        draw: 'heatmap'
      };
      L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);

    }
  </script>
</body>

</html>
```

