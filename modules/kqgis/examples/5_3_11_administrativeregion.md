# 5_3_11_administrativeregion

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_11_administrativeregion.html`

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
      var randomCount = citys.length;

      // 构造数据
      while (randomCount--) {
        var cityCenter = mapv.utilCityCenter.getCenterByCityName(citys[randomCount]);
        data.push({
          geometry: {
            type: 'Point',
            coordinates: [cityCenter.lng, cityCenter.lat]
          },
          text: citys[randomCount]
        });
      }

      //简单点图层
      var dataSet = new mapv.DataSet(data);
      var options = {
        draw: 'simple',
        size: 8,
        fillStyle: 'rgba(255, 50, 50, 0.6)',//填充颜色
        globalCompositeOperation: 'lighter',// 颜色叠加方式
        shadowColor: 'yellow',//光晕颜色
        shadowBlur: 10// 光晕模糊级数
      }
      L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);

      //文字层
      var dataSet = new mapv.DataSet(data);
      var options = {
        draw: 'text',
        avoid: true,// 开启文本标注避让
        size: 12,
        font: '18px Arial',//字体
        fillStyle: 'yellow',//填充颜色
        shadowColor: 'yellow',//光晕颜色
        shadowBlur: 10,// 光晕模糊级数
        offset: { // 文本偏移值
          x: 0,
          y: -12
        }
      }
      L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);

    }
  </script>
</body>

</html>
```

