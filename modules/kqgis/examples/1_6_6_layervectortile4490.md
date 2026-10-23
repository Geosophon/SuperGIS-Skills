# 1_6_6_layervectortile4490

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_6_6_layervectortile4490.html`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="mapbox_gl_4490" src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>
</head>

<body onload="onload()">
<div id="map" style="position:absolute;left:0px;right:0px;width:100%;height:100%;"></div>

<script>
  function onload() {
      var res = [];

      for (let i = 0; i < 18; i++) {
          res.push(0.7031249999998127 * 2 / (Math.pow(2, i)));
      }

      var proj4 = '+proj=longlat +ellps=GRS80 +no_defs';
      Proj4js.defs("EPSG:4490", proj4);

      // 初始化地图
      map = L.map('map', {
          zoomControl: false,
          center: [40, 116.9],
          zoom: 7,
          crs: L.Proj.CRS("EPSG:4490", {
              origin: [-180, 90],
              resolutions: res,
              bounds: L.bounds([-180, -90], [180, 90])
          })
      });

      L.kqmap.mapping.tiandituTileLayer({layerType: "vec", isDegree: true}).addTo(map);

      let options = {
        style: service_ip + '/KQGis/rest/services/jingjin4490/cache/style.json'
      };

      new L.kqmap.mapping.LayerVectorTile(options).addTo(map);
  }

</script>
</body>

</html>
```

