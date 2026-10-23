# 1_3_5_baidumap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_5_baidumap.html`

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
  var vecLayer, imgdLayer, imgzLayer, timeLayer, lightLayer, darkLayer, redalertLayer, googleliteLayer;
  var grassgreenLayer, midnightLayer, pinkLayer, darkgreenLayer, bluishLayer, grayscaleLayer, hardedgeLayer, map,
          layergroup;

  function changeLayers(value) {
    layergroup.clearLayers();

    if (value === 'vec') {
      vecLayer.addTo(layergroup);
    } else if (value === 'imgd') {
      imgdLayer.addTo(layergroup);
    } else if (value === 'imgz') {
      imgdLayer.addTo(layergroup);
      imgzLayer.addTo(layergroup);
    } else if (value === 'time') {
      vecLayer.addTo(layergroup);
      timeLayer.addTo(layergroup);
    } else if (value === 'light') {
      lightLayer.addTo(layergroup);
    } else if (value === 'dark') {
      darkLayer.addTo(layergroup);
    } else if (value === 'redalert') {
      redalertLayer.addTo(layergroup);
    } else if (value === 'googlelite') {
      googleliteLayer.addTo(layergroup);
    } else if (value === 'grassgreen') {
      grassgreenLayer.addTo(layergroup);
    } else if (value === 'midnight') {
      midnightLayer.addTo(layergroup);
    } else if (value === 'pink') {
      pinkLayer.addTo(layergroup);
    } else if (value === 'darkgreen') {
      darkgreenLayer.addTo(layergroup);
    } else if (value === 'bluish') {
      bluishLayer.addTo(layergroup);
    } else if (value === 'grayscale') {
      grayscaleLayer.addTo(layergroup);
    } else if (value === 'hardedge') {
      hardedgeLayer.addTo(layergroup);
    }
  }

  function onChange() {
    var value = $("#selector").val();
    changeLayers(value);
  };

  function onload() {
    var data = [
      {text: "百度全球矢量", value: "vec"},
      {text: "百度中国影像", value: "imgd"},
      {text: "百度全球注记", value: "imgz"},
      {text: "百度路况图", value: "time"},
      {text: "百度风格地图清新蓝", value: "light"},
      {text: "百度风格地图黑夜", value: "dark"},
      {text: "百度风格地图红色警戒", value: "redalert"},
      {text: "百度风格地图精简", value: "googlelite"},
      {text: "百度风格地图自然绿", value: "grassgreen"},
      {text: "百度风格地图午夜蓝", value: "midnight"},
      {text: "百度风格地图浪漫粉", value: "pink"},
      {text: "百度风格地图青春绿", value: "darkgreen"},
      {text: "百度风格地图清新蓝绿", value: "bluish"},
      {text: "百度风格地图高端灰", value: "grayscale"},
      {text: "百度风格地图强边界", value: "hardedge"}
    ];

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 4,
      height: 500,
      change: onChange
    });

    // 初始化地图
    map = L.map('map', {
      center: [30.543, 114.397],
      zoom: 2,
      zoomControl: false,
      crs: L.CRS.Baidu,
      customzoom: false,
    });

    layergroup = L.layerGroup();
    layergroup.addTo(map);

    vecLayer = L.kqmap.mapping.baiduTileLayer({layerType: "vec"});
    imgdLayer = L.kqmap.mapping.baiduTileLayer({layerType: "imgd"});
    imgzLayer = L.kqmap.mapping.baiduTileLayer({layerType: "imgz"});
    timeLayer = L.kqmap.mapping.baiduTileLayer({layerType: "time"});
    lightLayer = L.kqmap.mapping.baiduTileLayer({layerType: "light"});
    darkLayer = L.kqmap.mapping.baiduTileLayer({layerType: "dark"});
    redalertLayer = L.kqmap.mapping.baiduTileLayer({layerType: "redalert"});
    googleliteLayer = L.kqmap.mapping.baiduTileLayer({layerType: "googlelite"});
    grassgreenLayer = L.kqmap.mapping.baiduTileLayer({layerType: "grassgreen"});
    midnightLayer = L.kqmap.mapping.baiduTileLayer({layerType: "midnight"});
    pinkLayer = L.kqmap.mapping.baiduTileLayer({layerType: "pink"});
    darkgreenLayer = L.kqmap.mapping.baiduTileLayer({layerType: "darkgreen"});
    bluishLayer = L.kqmap.mapping.baiduTileLayer({layerType: "bluish"});
    grayscaleLayer = L.kqmap.mapping.baiduTileLayer({layerType: "grayscale"});
    hardedgeLayer = L.kqmap.mapping.baiduTileLayer({layerType: "hardedge"});

    changeLayers('light');
  }
</script>
</body>
</html>
```

