# 2_6_2_classificationanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_6_2_classificationanalysis.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,turf,leaflet.draw"
          src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/demo_setting.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css"/>
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <style>
    .classification_analysis {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 300px;
      height: 45px;
    }
    #maptools {
      display: flex;
      flex-direction: column;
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
    .my-div-icon {
      color: royalblue;
      font-weight: bold;
    }
    .my-target-icon {
      color: orangered;
      font-weight: bold;
      font-size: 24px;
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

    L.control.zoom().setPosition('topright').addTo(map);

    L.Control.ClassificationAnalysis = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'classification_analysis');
        var template = `<div id="maptools">
                            <div>
                                <span>分类分析类型</span>
                                <input id="type" type="text">
                            </div>
                        </div>
                        `;
        setTimeout(function () {
          $(".classification_analysis").append(template);
        });

        return control_html;
      },

    });
    L.control.classificationAnalysis = function(opts) {
      return new L.Control.ClassificationAnalysis(opts);
    };
    L.control.classificationAnalysis({ position: 'topleft' }).addTo(map);

    var icon = L.divIcon({
      html: `<i class="fa fa-plane fa-lg"></i>`,
      className: 'my-div-icon',
    });

    var targetPointIcon = L.divIcon({
      html: `<i class="fa fa-flag fa-lg"></i>`,
      className: 'my-target-icon',
      iconAnchor: [5,32]
    });


    setTimeout(function () {
      // 初始化kendo控件
      $("#type").kendoDropDownList({
        dataSource: ['nearestPoint']
      }).data('kendoDropDownList');

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      var targetMarker = null;
      var polylineLayer = null;
      var nearestLayer = null

      // 添加绘制点控件，绘制targetPoint
      var options = {
        position: 'topright',
        draw: {
          polyline: false, // 线
          polygon: false, // 面
          circle: false, // 圆
          rectangle: false, // 矩形
          marker: {
            icon: targetPointIcon
          }, // 标记点
          circlemarker: false
        }
      };
      var drawControl = new L.Control.Draw(options);
      map.addControl(drawControl);

      $.get("../data/airport.json", function (data) {
        var pointsArray = [];
        for (var i = 0; i < data.features.length; i++) {
          L.marker([
            data.features[i].geometry.center.y,
            data.features[i].geometry.center.x
          ], {icon})
            .bindPopup(data.features[i].fieldValues[9])
            .addTo(map)

          pointsArray.push(turf.point([data.features[i].geometry.center.x,data.features[i].geometry.center.y]))
        }

        var points = turf.featureCollection(pointsArray);

        // 监听绘制事件
        map.on(L.Draw.Event.CREATED, function (e) {
          // 第二次绘制时，删除第一次绘制的图层
          if (targetMarker) {
            // 移除查询点
            map.removeLayer(targetMarker);
            // 移除最近点
            map.removeLayer(nearestLayer);
            // 移除线图层
            map.removeLayer(polylineLayer);

            targetMarker = null;
            nearestLayer = null;
            polylineLayer = null;
          }

          targetMarker = L.marker(e.layer._latlng, {icon: targetPointIcon}).bindPopup(`查询点`).addTo(map);

          var targetPoint = turf.point([e.layer._latlng.lng, e.layer._latlng.lat])
          var nearest = turf.nearestPoint(targetPoint, points);

          nearestLayer = L.geoJSON(nearest).addTo(map);
          nearestLayer.bindPopup(`
            离查询点最近的机场是${data.features[nearest.properties.featureIndex].fieldValues[9]},
            距离${nearest.properties.distanceToPoint}千米
          `, {
            maxWidth: 200
          }).openPopup();

          polylineLayer = L.polyline([
            [e.layer._latlng.lat, e.layer._latlng.lng],
            [nearest.geometry.coordinates[1], nearest.geometry.coordinates[0]]
          ], {
            color: 'yellowgreen'
          }).addTo(map);
          map.flyToBounds(polylineLayer.getBounds());

        });
      });

    });
  }
</script>
</body>
</html>
```

