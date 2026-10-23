# 5_3_13_simplepolygon

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_13_simplepolygon.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="mapv"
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
      center: [22.70, 113.27],
      zoom: 9,
      zoomControl: false,
      crs: L.CRS.Baidu
    });

    // 添加百度地图 深色
    L.kqmap.mapping.baiduTileLayer({layerType: "dark"}).addTo(map);

    loadData();

    //示例数据来源为百度MapV的加偏数据，未做纠偏处理
    function loadData() {
      $.get('../data/guang_dong.json', function (geojson) {
        console.log(geojson);

        var dataSet1 = mapv.geojson.getDataSet(geojson);
        var citys = {
          '深圳市': 20,
          '广州市': 40,
          '佛山市': 60,
          '江门市': 80,
          '中山市': 100,
        };
        var data1 = dataSet1.get({
          filter: function (item) {
            if (!citys[item.name]) {
              return false;
            }

            item.count = citys[item.name];
            return true;
          }
        });
        dataSet1 = new mapv.DataSet(data1);
        var options = {
          gradient: {
            0: 'yellow',
            1: 'red'
          },
          globalAlpha: 0.8,
          draw: 'intensity'
        };

        var dataAttr = "数据来源" + "<a target='_blank' href='http://mapv.baidu.com/examples/geojson-guangdong.html'>MapV</a>";
        L.kqmap.overlay.mapVLayer(dataSet1, options, {attributionPrefix: dataAttr, attribution: ""}).addTo(map);

        var data2 = [];
        for (var key in citys) {
          var center = mapv.utilCityCenter.getCenterByCityName(key.replace('市', ''));
          data2.push(
              {
                geometry: {
                  type: 'Point',
                  coordinates: [center.lng, center.lat]
                },
                text: key
              }
          );
        }
        var dataSet2 = new mapv.DataSet(data2);
        var textOptions = {
          draw: 'text',
          font: '14px Arial',
          fillStyle: 'blue',
          shadowColor: 'white',
          shadowBlue: 20,
          zIndex: 11,
          shadowBlur: 10
        };
        L.kqmap.overlay.mapVLayer(dataSet2, textOptions).addTo(map);
      });
    }
  }
</script>
</body>
</html>
```

