# 2_1_12_copyright

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_1_12_copyright.html`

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
            width: 100px;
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
  function onload() {
    // 初始化地图
    var map = L.map("map", {
      center: [30.543, 114.397],
      zoom: 2,
      zoomControl: false,
      attributionControl: false
    });

    // 添加天地图 矢量图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "vec"
    }).addTo(map);

    // 添加天地图 矢量注记图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "cva"
    }).addTo(map);

    // 添加copyright
    var attribution = L.control.attribution().addAttribution(`Map Data <a href='http://www.tianditu.com' target='_blank'><img src='http://api.tianditu.com/img/map/logo.png' alt=""></a>`)
    attribution.setPosition("bottomright").addTo(map);

    $("#selector").kendoDropDownList({
      dataTextField: "text",
      dataValueField: "value",
      dataSource: [
        {text: "左下角", value: "bottomleft"},
        {text: "右下角", value: "bottomright"},
        {text: "右上角", value: "topright"},
      ],
      index: 1,
      change: onChange
    });

    function onChange() {
      var value = $("#selector").val();
      changeControl(value);
    }

    function changeControl(value) {
      if (value === "bottomleft") {
        $(".leaflet-control-attribution").css("display", "none");
        attribution.setPosition(value).addTo(map);
      }
      else if (value === "bottomright") {
        $(".leaflet-control-attribution").css("display", "none");
        attribution.setPosition(value).addTo(map);
      }
      else if (value === "topright") {
        $(".leaflet-control-attribution").css("display", "none");
        attribution.setPosition(value).addTo(map);
      }
    }
  }
</script>
</body>
</html>
```

