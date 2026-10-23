# 1_5_4_customscalemap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_5_4_customscalemap.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome"
          src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>

  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <style>
    #maptools {
      margin: 8px 7px 0 5px;
      position: absolute;
      left: 0px;
      top: 0px;
      font-size: 12px;
      z-index: 99999;
    }

    #maptools .k-dropdown {
      width: 170px;
      box-shadow: 2px 2px 2px #888888;
    }
  </style>
</head>
<body onload="onload()">
<div id="map"></div>
<div id="maptools">
  <input id="selector"/>
</div>
<script>
  let google4490layer, google4490customlayer, mixlayers;

  function changeLayers(value) {
      layergroup.clearLayers();

      if (value === 'google4490') {
          google4490layer.addTo(layergroup)
      } else if (value === '4490-cutom-scale-layer') {
          google4490customlayer.addTo(layergroup)
      } else if (value === 'mixlayers') {
          google4490customlayer.addTo(layergroup)
          google4490layer.addTo(layergroup)
      }
  }

  function onChange() {
      var value = $("#selector").val();
      changeLayers(value);
  }


  function onload() {

      var data = [
          {text: '两个图层叠加', value: 'mixlayers'},
          {text: '谷歌比例尺图层', value: 'google4490'},
          {text: '自定义比例尺图层', value: '4490-cutom-scale-layer'},
      ];
      $("#selector").kendoDropDownList({
          dataTextField: "text",
          dataValueField: "value",
          dataSource: data,
          index: 0,
          change: onChange
      });

      var res = [
          0.01189728101261470000,  // 5000000
          0.00594864050630733000,  // 2500000
          0.00237945620252293000,  // 1000000
          0.00118972810126147000,  //  500000
          0.00059486405063073300,  //  250000
          0.00023794562025229300,  //  100000
          0.00011897281012614700,  //   50000
          0.00005948640506307330,  //   25000
          0.00002379456202522930,  //   10000
          0.00001189728101261470,  //    5000
          0.00000475891240504586   //    2000

      ];
      var proj4 = '+proj=longlat +ellps=GRS80 +no_defs';
      Proj4js.defs("EPSG:4490", proj4);
      var crs = new L.Proj.CRS("EPSG:4490", {
          origin: [-180, 90],
          resolutions: res,
          bounds: L.bounds([-180, -90], [180, 90])
      });

      // 初始化地图
      var map = L.map('map', {
          zoomControl: false,
          center: [40, 116.3],
          zoom: 1,
          maxZoom: 22,
          crs: crs
      });
      layergroup = L.layerGroup();
      layergroup.addTo(map);

      L.control.zoom({
        position: 'topright'
      }).addTo(map);

      // 添加kq wmts图层
      var url = service_ip + '/KQGis/rest/services/jingjin4490custom/MapServer/WMTS';
      google4490customlayer = L.kqmap.mapping.wmtsLayer(url,
          {
              layer: [2, 3, 4, 6, 7],
              style: "default",
              tilematrixSet: "GoogleMapsCompatible",
              format: "image/png",
              maxZoom: 22,
              opacity: 0.5
          }
      )
      google4490customlayer.addTo(layergroup)

      // 添加自定义比例尺图层
      google4490layer = L.kqmap.mapping.scaleWMTSLayer(service_ip + '/KQGis/rest/services/jingjin4490/MapServer/WMTS', {
          scales:
              [591658710.9090,
              295829355.4545,
              147914677.72725,
              73957338.863625,
              36978669.4318125,
              18489334.71590625,
              9244667.357953125,
              4622333.6789765625,
              2311166.83948828125,
              1155583.419744140625,
              577791.7098720703125,
              288895.85493603515625,
              144447.927468017578125,
              72223.9637340087890625,
              36111.98186700439453125,
              18055.990933502197265625,
              9027.9954667510986328125,
              4513.99773337554931640625,
              2256.998866687774658203125],
          layer: [2, 3, 4, 6, 7],
          tilematrixSet: 'GoogleMapsCompatible',
          opacity: 0.5
      })
      google4490layer.addTo(layergroup)
  }
</script>
</body>
</html>
```

