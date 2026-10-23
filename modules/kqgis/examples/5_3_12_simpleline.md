# 5_3_12_simpleline

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_3_12_simpleline.html`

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
      center: [34, 108],
      zoom: 5,
      zoomControl: false,
      crs: L.CRS.Baidu
    });

    // 添加百度地图 深色
    L.kqmap.mapping.baiduTileLayer({layerType: "dark"}).addTo(map);

    loadData();

    //示例数据来源为百度MapV的加偏数据，未做纠偏处理
    function loadData() {
      var randomCount = 1000;
      var data = [];
      var citys = [
        "北京", "天津", "上海", "重庆", "石家庄", "太原", "呼和浩特",
        "哈尔滨", "长春", "沈阳", "济南", "南京", "合肥", "杭州", "南昌",
        "福州", "郑州", "武汉", "长沙", "广州", "南宁", "西安", "银川",
        "兰州", "西宁", "乌鲁木齐", "成都", "贵阳", "昆明", "拉萨", "海口"
      ];

      //自定义数据
      while (randomCount--) {
        var cityCenter1 = mapv.utilCityCenter.getCenterByCityName(citys[parseInt(Math.random() * citys.length)]);
        var cityCenter2 = mapv.utilCityCenter.getCenterByCityName(citys[parseInt(Math.random() * citys.length)]);
        data.push({
          geometry: {
            type: 'LineString',
            coordinates: [
              [cityCenter1.lng - 1 + Math.random() * 1, cityCenter1.lat - 1 + Math.random() * 1],
              [cityCenter2.lng - 1 + Math.random() * 1, cityCenter2.lat - 1 + Math.random() * 1]
            ]
          },
          count: 30 * Math.random()
        });
      }

      var dataSet = new mapv.DataSet(data);

      var options = {
        strokeStyle: 'rgba(255, 250, 50, 0.3)',
        shadowColor: 'rgba(255, 250, 50, 1)',
        shadowBlur: 20,
        lineWidth: 0.7,
        draw: 'simple'
      };
      L.kqmap.overlay.mapVLayer(dataSet, options).addTo(map);
    }
  }

</script>
</body>
</html>
```

