# 1_3_9_mapboxmap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_9_mapboxmap.html`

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
  var map, layergroup;
  var layermap = new Map;

  function changeLayers(value) {
    layergroup.clearLayers();
    layermap[value].addTo(layergroup);
  }

  function onChange() {
    var value = $("#selector").val();
    changeLayers(value);
  };

  function onload() {
    var data = [
      {text: "Mapbox Streets", value: "streets"},
      {text: "Mapbox Streets-Basic", value: "streets-basic"},
      {text: "Mapbox Dark", value: "dark"},
      {text: "Mapbox Light", value: "light"},
      {text: "Mapbox Satellite", value: "satellite"},
      {text: "Mapbox Streets-Satellite", value: "streets-satellite"},
      {text: "Mapbox Emerald", value: "emerald"},
      {text: "Mapbox White", value: "white"},
      {text: "Mapbox Red", value: "red"},
      {text: "Mapbox Wheatpaste", value: "wheatpaste"},
      {text: "Mapbox Run-Bike-Hike", value: "run-bike-hike"},
      {text: "Mapbox Pencil", value: "pencil"},
      {text: "Mapbox Pirates", value: "pirates"},
      {text: "Mapbox Outdoors", value: "outdoors"},
      {text: "Mapbox Comic", value: "comic"},
      {text: "Mapbox High-Contrast", value: "high-contrast"}
    ];

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 0,
      height: 500,
      change: onChange
    });

    // 初始化地图
    map = L.map('map', {
      center: [30, 114],
      zoom: 5,
      zoomControl: false
    });

    layergroup = L.layerGroup();
    layergroup.addTo(map);

    layermap["streets"] = L.kqmap.mapping.mapboxTileLayer({layerType: "streets"});
    layermap["streets-basic"] = L.kqmap.mapping.mapboxTileLayer({layerType: "streets-basic"});
    layermap["dark"] = L.kqmap.mapping.mapboxTileLayer({layerType: "dark"});
    layermap["light"] = L.kqmap.mapping.mapboxTileLayer({layerType: "light"});
    layermap["satellite"] = L.kqmap.mapping.mapboxTileLayer({layerType: "satellite"});
    layermap["streets-satellite"] = L.kqmap.mapping.mapboxTileLayer({layerType: "streets-satellite"});
    layermap["emerald"] = L.kqmap.mapping.mapboxTileLayer({layerType: "emerald"});
    layermap["white"] = L.kqmap.mapping.mapboxTileLayer({layerType: "white"});
    layermap["red"] = L.kqmap.mapping.mapboxTileLayer({layerType: "red"});
    layermap["wheatpaste"] = L.kqmap.mapping.mapboxTileLayer({layerType: "wheatpaste"});
    layermap["run-bike-hike"] = L.kqmap.mapping.mapboxTileLayer({layerType: "run-bike-hike"});
    layermap["pencil"] = L.kqmap.mapping.mapboxTileLayer({layerType: "pencil"});
    layermap["pirates"] = L.kqmap.mapping.mapboxTileLayer({layerType: "pirates"});
    layermap["outdoors"] = L.kqmap.mapping.mapboxTileLayer({layerType: "outdoors"});
    layermap["comic"] = L.kqmap.mapping.mapboxTileLayer({layerType: "comic"});
    layermap["high-contrast"] = L.kqmap.mapping.mapboxTileLayer({layerType: "high-contrast"});

    changeLayers('streets');
  }
</script>
</body>
</html>
```

