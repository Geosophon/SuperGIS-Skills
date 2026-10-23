# 1_3_2_tiandituwgs84map

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_2_tiandituwgs84map.html`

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
      margin: 8px 7px;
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
  var vecLayer, cvaLayer, evaLayer, imgLayer, ciaLayer, eiaLayer, terLayer, ctaLayer, map, layergroup;

  function changeLayers(value) {
    layergroup.clearLayers();

    if (value === 'vec') {
      vecLayer.addTo(layergroup);
    }
    else if (value === 'cva') {
      vecLayer.addTo(layergroup);
      cvaLayer.addTo(layergroup);
    }
    else if (value === 'eva') {
      vecLayer.addTo(layergroup);
      evaLayer.addTo(layergroup);
    }
    else if (value === 'img') {
      imgLayer.addTo(layergroup);
    }
    else if (value === 'cia') {
      imgLayer.addTo(layergroup);
      ciaLayer.addTo(layergroup);
    }
    else if (value === 'eia') {
      imgLayer.addTo(layergroup);
      eiaLayer.addTo(layergroup);
    }
    else if (value === 'ter') {
      terLayer.addTo(layergroup);
    }
    else if (value === 'cta') {
      terLayer.addTo(layergroup);
      ctaLayer.addTo(layergroup);
    }
  }

  function onChange() {
    var value = $("#selector").val();
    changeLayers(value);
  };

  function onload() {
    var data = [
      {text: "天地图全球矢量", value: "vec"},
      {text: "天地图全球中文矢量注记", value: "cva"},
      {text: "天地图全球英文矢量注记", value: "eva"},
      {text: "天地图全球影像", value: "img"},
      {text: "天地图全球中文影像注记", value: "cia"},
      {text: "天地图全球英文影像注记", value: "eia"},
      {text: "天地图全球地形晕染图", value: "ter"},
      {text: "天地图全球地形中文注记", value: "cta"},
    ];

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 1,
      change: onChange
    });

    // 初始化地图
    map = L.map('map', {
      crs: L.CRS.TianDiTu_WGS84CRS,
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    layergroup = L.layerGroup();
    layergroup.addTo(map);

    vecLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "vec", isDegree: true});
    cvaLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "cva", isDegree: true});
    evaLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "eva", isDegree: true});
    imgLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "img", isDegree: true});
    ciaLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "cia", isDegree: true});
    eiaLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "eia", isDegree: true});
    terLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "ter", isDegree: true});
    ctaLayer = L.kqmap.mapping.tiandituTileLayer({layerType: "cta", isDegree: true});

    changeLayers('cva');
  }
</script>
</body>
</html>
```

