# 2_6_1_interpolationanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_6_1_interpolationanalysis.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,turf"
          src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <style>
    .interpolation_analysis {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 300px;
      height: 90px;
    }
    #maptools {
      display: flex;
      flex-direction: column;
      margin-top: 5px;
    }
    #maptools div {
      width: 300px;
      display: flex;
      justify-content: space-around;
      align-items: center;
      margin: 5px 0;
    }
    #maptools div > span:nth-of-type(1) {
      display: flex;
      justify-content: flex-end;
      width: 90px;
      padding: 10px;
    }
    #maptools div > span:nth-of-type(2) {
      width: 200px;
    }
    #maptools > div button {
      width: 148px;
    }
  </style>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
function onload() {
  // 初始化地图
  var map = L.map("map", {
    center: [34.543, 104.397],
    zoom: 4,
    zoomControl: false
  });

  L.kqmap.mapping.gaodeTileLayer({layerGroup: "vec"}).addTo(map);

  L.Control.InterpolationAnalysis = L.Control.extend({
    onAdd: function (map) {
      var control_html =  L.DomUtil.create('div', 'interpolation_analysis');
      var template = `<div id="maptools">
                            <div>
                                <span>插值分析类型</span>
                                <input id="type" type="text">
                            </div>
                            <div>
                                <button id="add">创建Tin</button>
                                <button id="delete">清除结果</button>
                            </div>
                        </div>
                        `;
      setTimeout(function () {
        $(".interpolation_analysis").append(template);
      });

      return control_html;
    },

  });
  L.control.interpolationAnalysis = function(opts) {
    return new L.Control.InterpolationAnalysis(opts);
  };
  L.control.interpolationAnalysis({ position: 'topleft' }).addTo(map);

  setTimeout(function () {
    $("#type").kendoDropDownList({
      dataSource: ['tin']
    }).data('kendoDropDownList');
    var addButton = $("#add").kendoButton().data("kendoButton");
    var deleteButton = $("#delete").kendoButton({
      enable: false
    }).data("kendoButton");

    L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

    // 随机生成点数据
    var points = turf.randomPoint(30, {bbox: [100, 25, 120, 40]});
    console.log(points)
    var pointsLayer = L.geoJSON(points).addTo(map);
    map.fitBounds(pointsLayer.getBounds());

    var tinLayer = null;
    $("#add").on("click", function () {
      console.log(111)
      // add a random property to each point between 0 and 9
      for (var i = 0; i < points.features.length; i++) {
        points.features[i].properties.z = ~~(Math.random() * 9);
      }
      var tin = turf.tin(points, 'z');
      tinLayer = L.geoJSON(tin).addTo(map)
      map.flyToBounds(tinLayer.getBounds());

      addButton.enable(false);
      deleteButton.enable(true);
    });

    $("#delete").on("click", function () {
      map.removeLayer(tinLayer);
      addButton.enable(true);
      deleteButton.enable(false);
    });
  })
}
</script>
</body>
</html>
```

