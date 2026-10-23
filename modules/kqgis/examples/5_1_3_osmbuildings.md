# 5_1_3_osmbuildings

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_1_3_osmbuildings.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.osmbuildings"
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
      center: [39.914, 116.450],
      zoom: 17,
      zoomControl: false,
    });

    // 添加天地图 矢量图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "vec"
    }).addTo(map);

    // 添加天地图 矢量注记图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "cva"
    }).addTo(map);


    var data = null;

    function bindPopup(evt) {
      var name = getFeatureNameById(evt.feature);
      name = name || "<span style='color:red'>" + resources.text_noData + "</span>";
      L.popup().setContent(name).setLatLng(L.latLng(evt.lat, evt.lon)).openOn(map);
    }

    function getFeatureNameById(id) {
      if (!id) {
        return null;
      }
      var features = data.features;
      for (var i = 0; i < features.length; i++) {
        if (features[i].properties.id === id) {
          return features[i].properties.name;
        }
      }
    }

    KQCommon.NetworkTools.httpRequest({
      url: '../data/buildings.json'
    }, (v) => {
      data = JSON.parse(v.request.response);
      var osmb = new OSMBuildings(map)
          .date(new Date(2020, 7, 7, 16, 30))
          .set(data)
          .click(bindPopup);

      L.control.layers({}, {Buildings: osmb}).addTo(map);
    }, (e) => {
      console.log(e);
    });
  }
</script>
</body>
</html>
```

