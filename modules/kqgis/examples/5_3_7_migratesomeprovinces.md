# 5_3_7_migratesomeprovinces

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_7_migratesomeprovinces.html`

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


      // 加载迁徙的数据
      $.get('../data/china.json', function (geojson) {
        //构造数据
        var geojsonDataSet = mapv.geojson.getDataSet(geojson);
        var to = '北京';

        var qianxi = new mapv.DataSet([{
          from: '河北',
          count: 354551,
          to: to
        },
        {
          from: '天津',
          count: 97323,
          to: to
        },
        {
          from: '山东',
          count: 28664,
          to: to
        },
        {
          from: '山西',
          count: 16650,
          to: to
        },
        {
          from: '辽宁',
          count: 14379,
          to: to
        },
        {
          from: '河南',
          count: 10980,
          to: to
        },
        {
          from: '内蒙古自治区',
          count: 9603,
          to: to
        },
        {
          from: '江苏',
          count: 4536,
          to: to
        },
        {
          from: '上海',
          count: 3556,
          to: to
        },
        {
          from: '广东',
          count: 2600,
          to: to
        }]);
        var qianxiData = qianxi.get();

        var lineData = [];
        var pointData = [];
        var textData = [];
        var timeData = [];
        var citys = {}

        for (var i = 0; i < qianxiData.length; i++) {
          var fromCenter = mapv.utilCityCenter.getCenterByCityName(qianxiData[i].from);
          var toCenter = mapv.utilCityCenter.getCenterByCityName(qianxiData[i].to);
          if (!fromCenter || !toCenter) {
            continue;
          }
          citys[qianxiData[i].from] = qianxiData[i].count;
          citys[qianxiData[i].to] = 100;
          pointData.push({
            geometry: {
              type: 'Point',
              coordinates: [fromCenter.lng, fromCenter.lat]
            }
          });
          pointData.push({
            geometry: {
              type: 'Point',
              coordinates: [toCenter.lng, toCenter.lat]
            }
          });
          textData.push({
            geometry: {
              type: 'Point',
              coordinates: [fromCenter.lng, fromCenter.lat]
            },
            text: qianxiData[i].from
          });
          textData.push({
            geometry: {
              type: 'Point',
              coordinates: [toCenter.lng, toCenter.lat]
            },
            text: qianxiData[i].to
          });

          var curve = mapv.utilCurve.getPoints([fromCenter, toCenter]);

          for (j = 0; j < curve.length; j++) {
            timeData.push({
              geometry: {
                type: 'Point',
                coordinates: curve[j]
              },
              count: 1,
              time: j
            });
          }

          lineData.push({
            geometry: {
              type: 'LineString',
              coordinates: curve
            },
            count: 30 * Math.random()
          });

        }

        //分段值渐变色面层
        var data = geojsonDataSet.get({
          filter: function (item) {
            if (!citys[item.name]) {
              return false;
            }
            item.count = citys[item.name];
            return true;
          }
        });
        geojsonDataSet = new mapv.DataSet(data);
        var geojsonOptions = {
          gradient: {//显示的颜色渐变范围
            0: 'rgba(55, 50, 250, 0.4)',
            1: 'rgba(55, 50, 250, 1)'
          },
          max: 354551,
          draw: 'intensity'
        }
        L.kqmap.overlay.mapVLayer(geojsonDataSet, geojsonOptions).addTo(map);

        //文字层
        var textDataSet = new mapv.DataSet(textData);
        var textOptions = {
          draw: 'text',
          font: '14px Arial',//字体
          fillStyle: 'white',//填充颜色
          shadowColor: 'yellow',//光晕颜色
          shadowBlue: 10,// 光晕模糊级数
          zIndex: 11,//层级
        }
        L.kqmap.overlay.mapVLayer(textDataSet, textOptions).addTo(map);

        //简单线层
        var lineDataSet = new mapv.DataSet(lineData);
        var lineOptions = {
          strokeStyle: 'rgba(255, 250, 50, 0.8)',//轮廓颜色
          shadowColor: 'rgba(255, 250, 50, 1)',//光晕颜色
          shadowBlur: 20,// 光晕模糊级数
          lineWidth: 2,
          zIndex: 100,//层级
          draw: 'simple'
        }
        L.kqmap.overlay.mapVLayer(lineDataSet, lineOptions).addTo(map);

        //简单点层
        var pointOptions = {
          fillStyle: 'rgba(254,175,3,0.7)',//填充颜色
          shadowColor: 'rgba(55, 50, 250, 0.5)',//光晕颜色
          shadowBlur: 10,// 光晕模糊级数
          size: 5,
          zIndex: 10,//层级
          draw: 'simple'
        }
        var pointDataSet = new mapv.DataSet(pointData);
        L.kqmap.overlay.mapVLayer(pointDataSet, pointOptions).addTo(map);

        //动态迁徙点层
        var timeDataSet = new mapv.DataSet(timeData);
        var timeOptions = {
          fillStyle: 'rgba(255, 250, 250, 0.5)',//填充颜色
          zIndex: 200,//层级
          size: 2.5,
          animation: {
            type: 'time',// 按时间展示动画
            stepsRange: {// 动画时间范围,time字段中值
              start: 0,
              end: 50
            },
            trails: 10,// 时间动画的拖尾大小
            duration: 2,// 单个动画的时间，单位秒
          },
          draw: 'simple'
        }
        L.kqmap.overlay.mapVLayer(timeDataSet, timeOptions).addTo(map);
      });
    }

  </script>
</body>

</html>
```

