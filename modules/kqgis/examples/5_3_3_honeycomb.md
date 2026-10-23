# 5_3_3_honeycomb

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_3_honeycomb.html`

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
          layerType: 'ChinaOnlineStreetPurplishBlue'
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
        });
      }

      //蜂窝聚合图层
      var dataSet = new mapv.DataSet(data);
      var options = {
        shadowColor: 'rgba(255, 250, 50, 1)',//光晕颜色
        shadowBlur: 20,// 光晕模糊级数
        max: 100,//权重最大值
        size: 50,//单格大小
        label: {
          show: true,
          fillStyle: 'white',
        },
        globalAlpha: 0.5,//透明度
        gradient: {
          0.25: 'rgb(0,0,255)',
          0.55: 'rgb(0,255,0)',
          0.85: 'yellow',
          1.0: 'rgb(255,0,0)',
        },
        draw: 'honeycomb',
      };
      L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);

    }
  </script>
</body>

</html>
```

