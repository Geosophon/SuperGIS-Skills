# 5_3_8_wuhanvehicletrack

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_8_wuhanvehicletrack.html`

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
        center: [30.598428, 114.321317],
        zoom: 10,
        minZoom: 2,
        zoomControl: false,
        maxBounds: bounds
      });

      // 添加智图 矢量图层 午夜蓝
      L.kqmap.mapping.geoqTileLayer({
        layerType: "ChinaOnlineStreetPurplishBlue",
      }).addTo(map);

      var data = [];
      var timeData = [];

      // 加载迁徙的数据
      $.get('../data/wuhan-car', function (rs) {
        rs = rs.split("\n");
        var maxLength = 0;
        for (var i = 0; i < rs.length; i++) {
          var item = rs[i].split(',');
          var coordinates = [];
          if (item.length > maxLength) {
            maxLength = item.length;
          }
          for (j = 0; j < item.length; j += 2) {
            var coor = L.CRS.EPSG3857.unproject(L.point(parseFloat(item[j]), parseFloat(item[j + 1])));

            coordinates.push([coor.lng, coor.lat]);
            timeData.push({
              geometry: {
                type: 'Point',
                coordinates: [coor.lng, coor.lat]
              },
              count: 1,
              time: j
            });
          }
          data.push({
            geometry: {
              type: 'LineString',
              coordinates: coordinates
            }
          });
        }

        //简单线层
        var dataSet = new mapv.DataSet(data);
        var options = {
          strokeStyle: 'rgba(53,57,255,0.5)',//轮廓颜色
          shadowColor: 'rgba(53,57,255,0.2)',//光晕颜色
          shadowBlur: 3,// 光晕模糊级数
          lineWidth: 3.0,
          draw: 'simple'
        }
        L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);

        //动态点层
        var dataSet = new mapv.DataSet(timeData);
        var options = {
          fillStyle: 'rgba(255, 250, 250, 0.2)',//填充颜色
          globalCompositeOperation: "lighter",// 颜色叠加方式
          size: 1.5,
          animation: {
            stepsRange: {// 动画时间范围,time字段中值
              start: 0,
              end: 100
            },
            trails: 3,// 时间动画的拖尾大小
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

