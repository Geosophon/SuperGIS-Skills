# 1_3_6_googlemap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/1_3_6_googlemap.html`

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

        .info {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 250px;
        }
    </style>
</head>
<body onload="onload()">
<div id="map"></div>
<div id="maptools">
    <input id="selector"/>
</div>

<script type="text/javascript">
  var sateLayer, reliefLayer, vecLayer, imgLayer, ciaLayer, tagLayer, terLayer, tagTerLayer, map, layerGroup;

  function changeLayers(value) {
    layerGroup.clearLayers();

    console.log("value: " + value);

    if (value === "sate") {
      sateLayer.addTo(layerGroup);
    }
    else if (value === "relief") {
      reliefLayer.addTo(layerGroup);
    }
    else if (value === "vec") {
      vecLayer.addTo(layerGroup);
    }
    else if (value === "img") {
      imgLayer.addTo(layerGroup);
    }
    else if (value === "cia") {
      ciaLayer.addTo(layerGroup);
    }
    else if (value === "tag") {
      tagLayer.addTo(layerGroup);
    }
    else if (value === "ter") {
      terLayer.addTo(layerGroup);
    }
    else if (value === "tag-ter") {
      tagTerLayer.addTo(layerGroup);
    }
  }

  function onChange() {
    var value = $("#selector").val();
    changeLayers(value);
  }

  function onload() {
    var data = [
      {text: "谷歌地图全球矢量", value: "vec"},
      {text: "谷歌地图全球影像", value: "sate"},
      {text: "谷歌地图全球地形渲晕图", value: "relief"},
      {text: "谷歌地图全球影像注记", value: "cia"},
      {text: "谷歌地图全球注记", value: "tag"},
      {text: "谷歌地图全球地形图", value: "ter"},
      {text: "谷歌地图全球地形图注记", value: "tag-ter"}
    ];

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: data,
      index: 0,
      change: onChange
    });

    // 初始化地图
    map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 4,
      zoomControl: false
    });

    layerGroup = L.layerGroup();
    layerGroup.addTo(map);

    sateLayer = L.kqmap.mapping.googleTileLayer({layerType: "sate"});
    reliefLayer = L.kqmap.mapping.googleTileLayer({layerType: "relief"});
    vecLayer = L.kqmap.mapping.googleTileLayer({layerType: "vec"});
    imgLayer = L.kqmap.mapping.googleTileLayer({layerType: "img"});
    ciaLayer = L.kqmap.mapping.googleTileLayer({layerType: "cia"});
    tagLayer = L.kqmap.mapping.googleTileLayer({layerType: "tag"});
    terLayer = L.kqmap.mapping.googleTileLayer({layerType: "ter"});
    tagTerLayer = L.kqmap.mapping.googleTileLayer({layerType: "tag-ter"});

    changeLayers("vec");

    // info控件
    L.Control.Info = L.Control.extend({
      onAdd: function (map) {
        var control_html = L.DomUtil.create('div', 'info');
        var template = '<div>如果地图无法显示，可能是谷歌服务器不能访问。如需访问，请科学上网。</div>';
        setTimeout(function () {
          $(".info").append(template);
        });
        return control_html;
      }
    });
    L.control.info = function (opts) {
      return new L.Control.Info(opts);
    };
    L.control.info({position: 'bottomleft'}).addTo(map);
  }

</script>
</body>
</html>
```

