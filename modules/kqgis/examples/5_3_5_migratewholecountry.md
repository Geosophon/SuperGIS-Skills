# 5_3_5_migratewholecountry

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_5_migratewholecountry.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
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
      L.kqmap.mapping.geoqTileLayer({
        layerType: "ChinaOnlineStreetPurplishBlue",
      }).addTo(map);

      var randomCount = 1000;
      var data = [];
      var timeData = [];

      function curive(fromPoint, endPoint, n) {
        var delLng = (endPoint.lng - fromPoint.lng) / n;
        var delLat = (endPoint.lat - fromPoint.lat) / n;

        for (var i = 0; i < n; i++) {
          var pointNLng = fromPoint.lng + delLng * i;
          var pointNLat = fromPoint.lat + delLat * i;
          timeData.push({
            geometry: {
              type: 'Point',
              coordinates: [pointNLng, pointNLat]
            },
            count: 1,
            time: i
          });
        }
      }

      // 加载迁徙的数据
      $.get('../data/qianxi-time', function (rs) {
        var items = rs.split('|');
        var count = 20;
        for (var i = 0; i < items.length; i++) {
          var itemArr = items[i].split('t');
          for (var k = 0; k < itemArr.length; k++) {
            if (!!itemArr[k]) {
              var item = itemArr[k].split('n');
              if (item[0] === '起点城市' || item[0] === '迁出城市') {
                var cityBegin = item[1];
              }
              if (item[0] !== '起点城市' || item[0] !== '迁出城市' && item.length > 1) {
                var cityCenter1 = mapv.utilCityCenter.getCenterByCityName(item[0].replace(/市|省/, ""));
                var cityCenter2 = mapv.utilCityCenter.getCenterByCityName(cityBegin.replace(/市|省/, ""));
                if (cityCenter1) {
                  if (Math.random() > 0.7) {
                    curive(cityCenter2, cityCenter1, 50);
                  }
                  data.push({
                    geometry: {
                      type: 'LineString',
                      coordinates: [[cityCenter1.lng, cityCenter1.lat], [cityCenter2.lng, cityCenter2.lat]]
                    },
                    count: 100 * Math.random()
                  });
                }
              }
            }
          }
        }

        //分段值渐变色线图层
        var dataSet = new mapv.DataSet(data);
        var options = {
          globalCompositeOperation: 'lighter',// 颜色叠加方式
          gradient: { 0: 'rgba(55, 50, 250, 0)', 1: 'rgba(55, 50, 250, 1)' },// 显示的颜色渐变范围
          lineWidth: 0.2,
          draw: 'intensity'
        }
        L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);

        //动态点图
        var dataSet = new mapv.DataSet(timeData);
        var options = {
          fillStyle: 'rgba(255, 250, 250, 0.9)',// 填充颜色
          size: 0.5,//大小
          animation: {
            type: 'time',// 按时间展示动画
            stepsRange: {// 动画时间范围,time字段中值
              start: 0,
              end: 50
            },
            trails: 1,// 时间动画的拖尾大小
            duration: 5,// 单个动画的时间，单位秒
          },
          draw: 'simple'
        }
        L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);

      });
    }

  </script>
</body>

</html>
```

