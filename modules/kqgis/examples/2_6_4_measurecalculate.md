# 2_6_4_measurecalculate

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_6_4_measurecalculate.html`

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
  <script src="../js/tools.js"></script>
  <style>
    .measure_calculate {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 300px;
      min-height: 50px;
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
      margin: 10px 0 5px 0;
    }
    #maptools div > span:nth-of-type(1) {
      display: flex;
      justify-content: flex-end;
      width: 85px;
      padding: 10px;
    }
    #maptools > div > button {
      width: 148px;
    }
    #maptools > button {
      margin: 10px 0 5px 0;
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

    // MeasureCalculate控件
    L.Control.MeasureCalculate = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'measure_calculate');
        var template = `<div id="maptools">
                            <div class="type">
                                <span>测量分析类型</span>
                                <input id="type" type="text">
                            </div>
                            <div class="units">
                                <span>距离的单位</span>
                                <input id="units" type="text">
                            </div>
                            <div class="distance">
                                <span>距起点距离</span>
                                <input id="distance" type="text">
                            </div>
                            <div class="bearing" style="display: none">
                                <span>方位</span>
                                <input id="bearing" type="text">
                            </div>
                            <div class="steps" style="display: none">
                                <span>步长</span>
                                <input id="steps" type="text">
                            </div>
                            <div class="radius" style="display: none">
                                <span>半径</span>
                                <input id="radius" type="text">
                            </div>
                            <div class="along_btn">
                                <button class="add">点击生成对应的点</button>
                                <button class="delete">点击取消点</button>
                            </div>
                            <button class="area_btn" style="display: none">计算当前图层的面积</button>
                            <div class="bbox_btn" style="display: none">
                                <button class="add">点击生成bounds</button>
                                <button class="delete">点击取消bounds</button>
                            </div>
                            <button class="center_btn" style="display: none">获取中心点</button>
                            <div class="destination_btn" style="display: none">
                                <button class="add">点击显示目标点</button>
                                <button class="delete">点击取消目标点</button>
                            </div>
                            <button class="distance_btn" style="display: none">计算两点间的距离</button>
                            <button class="midpoint_btn" style="display: none">获取两点间的中点</button>
                            <div class="square_btn" style="display: none">
                                <button class="add">生成最小外切正方形</button>
                                <button class="delete">取消外切正方形</button>
                            </div>
                            <button class="greatCircle_btn" style="display: none">计算大圆航线</button>
                            <div class="bezierSpline_btn" style="display: none">
                                <button class="add">生成bezier曲线</button>
                                <button class="delete">取消bezier曲线</button>
                            </div>
                            <div class="buffer_btn" style="display: none">
                                <button class="add">生成标记点缓冲区</button>
                                <button class="delete">取消标记点缓冲区</button>
                            </div>
                            <div class="circle_btn" style="display: none">
                                <button class="add">生成圆多边形</button>
                                <button class="delete">取消圆多边形</button>
                            </div>
                        </div>
                        `;
        setTimeout(function () {
          $(".measure_calculate").append(template);
        });

        return control_html;
      },

    });
    L.control.measureCalculate = function(opts) {
      return new L.Control.MeasureCalculate(opts);
    };
    L.control.measureCalculate({ position: 'topleft' }).addTo(map);


    var startIcon = L.icon({
      iconUrl: '../images/measurecalculate/start_trans.png',
      iconAnchor: [10, 10]
    });
    var endIcon = L.icon({
      iconUrl: '../images/measurecalculate/end_trans.png',
      iconAnchor: [10, 10]
    });
    var centerPointIcon = L.icon({
      iconUrl: '../images/measurecalculate/marker-gold.png',
      iconAnchor: [22, 40]
    });

    L.marker([30.67, 104.07], {icon: startIcon}).addTo(map);
    L.marker([31.23, 121.47], {icon: endIcon}).addTo(map);
    var alongLine = turf.lineString([[104.07,30.67],[121.47,31.23]]);
    var alongLineLayer = L.geoJSON(alongLine, {color: 'blue'}).addTo(map);
    map.flyToBounds(alongLineLayer.getBounds());

    var alongPoint = null;
    var areaPolygonLayer = null;
    var bboxLineLayer = null;
    var bboxBoundsLayer = null;
    var centerPoints = null;
    var destinationPoint = null;
    var distancePoint1 = null;
    var distancePoint2 = null;
    var distanceLineLayer = null;
    var midpoint1 = null;
    var midpoint2 = null;
    var midpointLayer = null;
    var squareLayer = null;
    var squareBbox = null;
    var squareBoundsLayer = null;
    var bezierSimpleLineLayer = null;
    var bezierLineLayer = null;
    var bufferMarker = null;
    var bufferLayer = null;
    var circleMarker = null;
    var circleLayer = null;

    setTimeout(function () {
      $("#type").kendoDropDownList({
        dataSource: [
          'along', 'area', 'bbox', 'center', 'destination', 'distance', 'midpoint',
          'square', 'greatCircle', 'bezierSpline', 'buffer', 'circle'
        ],
        height: 1000,
        change: typeOnChange
      }).data('kendoDropDownList');
      var unitsKendo = $("#units").kendoDropDownList({
        dataSource: [
          { text: '千米', value: 'kilometers' },
          { text: '英里', value: 'miles' },
          { text: '度', value: 'degrees' },
          { text: '弧度', value: 'radians' },
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: unitsOnChange
      }).data('kendoDropDownList');
      var distanceKendo = $("#distance").kendoNumericTextBox({value: 200}).data("kendoNumericTextBox");
      $("#bearing").kendoNumericTextBox({
        max: 180,
        min: -180,
        placeholder: '-180度到180度之间',
      }).data("kendoNumericTextBox");
      var stepsKendo = $("#steps").kendoNumericTextBox({value: 50}).data("kendoNumericTextBox");
      var radiusKendo = $("#radius").kendoNumericTextBox({value: 200}).data("kendoNumericTextBox");
      $("button").kendoButton().data("kendoButton");
      var alongAdd = $(".along_btn button:nth-child(1)").kendoButton().data("kendoButton");
      var alongDelete = $(".along_btn button:nth-child(2)").kendoButton({enable: false}).data("kendoButton");
      var areaButton = $(".area_btn").kendoButton({enable: false}).data("kendoButton");
      var bboxAdd = $(".bbox_btn button:nth-child(1)").kendoButton({enable: false}).data("kendoButton");
      var bboxDelete = $(".bbox_btn button:nth-child(2)").kendoButton({enable: false}).data("kendoButton");
      var destinationAdd = $(".destination_btn button:nth-child(1)").kendoButton().data("kendoButton");
      var destinationDelete = $(".destination_btn button:nth-child(2)").kendoButton({enable: false}).data("kendoButton");
      var squareAdd = $(".square_btn button:nth-child(1)").kendoButton({enable: false}).data("kendoButton");
      var squareDelete = $(".square_btn button:nth-child(2)").kendoButton({enable: false}).data("kendoButton");
      var bezierSplineAdd = $(".bezierSpline_btn button:nth-child(1)").kendoButton({enable: false}).data("kendoButton");
      var bezierSplineDelete = $(".bezierSpline_btn button:nth-child(2)").kendoButton({enable: false}).data("kendoButton");
      var bufferAdd = $(".buffer_btn button:nth-child(1)").kendoButton({enable: false}).data("kendoButton");
      var bufferDelete = $(".buffer_btn button:nth-child(2)").kendoButton({enable: false}).data("kendoButton");
      var circleAdd = $(".circle_btn button:nth-child(1)").kendoButton({enable: false}).data("kendoButton");
      var circleDelete = $(".circle_btn button:nth-child(2)").kendoButton({enable: false}).data("kendoButton");

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      var units = $("#units").val();
      var distance = $("#distance").val();
      var bearing = $("#bearing").val();
      var steps = $("#steps").val();
      var radius = $("#radius").val();

      function removeAllLayers() {
        //移除除底图外的所有图层
        map.eachLayer(function (layer) {
          if (!layer._container || ('' + $(layer._container).attr('class')).replace(/\s/g, '') !== 'leaflet-layer') {
            layer.remove();
          }
        });

        // 移除绘制控件
        $(".leaflet-draw").css("display", "none")

        // 移除zoom控件
        $(".leaflet-control-zoom").css("display", "none")
      }

      function typeOnChange() {
        var type = $("#type").val();
        map.off(L.Draw.Event.CREATED);
        if (type === 'along') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".units").css('display', 'flex');
          $(".distance").css('display', 'flex');
          $(".along_btn").css('display', 'flex');
          $(".along_btn button").css('display', 'flex');
          unitsKendo.select(0);
          distanceKendo.value(200);
          alongAdd.enable(true);
          alongDelete.enable(false);

          removeAllLayers();

          var startIcon = L.icon({
            iconUrl: '../images/measurecalculate/start_trans.png',
            iconAnchor: [10, 10]
          });
          var endIcon = L.icon({
            iconUrl: '../images/measurecalculate/end_trans.png',
            iconAnchor: [10, 10]
          });
          L.marker([30.67, 104.07], {icon: startIcon}).addTo(map);
          L.marker([31.23, 121.47], {icon: endIcon}).addTo(map);
          var alongLine = turf.lineString([[104.07,30.67],[121.47,31.23]]);
          alongLineLayer = L.geoJSON(alongLine, {color: 'blue'}).addTo(map);
          map.flyToBounds(alongLineLayer.getBounds());
        }
        else if (type === 'area') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".area_btn").css('display', 'flex');
          areaButton.enable(false);

          removeAllLayers();

          L.control.zoom().setPosition('topright').addTo(map);
          var editableLayers = new L.FeatureGroup();
          map.addLayer(editableLayers);
          var options = {
            position: 'topright',
            draw: {
              polyline: false, // 线
              polygon: {}, // 面
              circle: false, // 圆
              rectangle: false, // 矩形
              marker: false, // 标记点
              circlemarker: false
            },
          };
          var drawControl = new L.Control.Draw(options);
          map.addControl(drawControl);
          map.on(L.Draw.Event.CREATED, function (e) {
            editableLayers.addLayer(e.layer);
            // 当前绘制的图层
            areaPolygonLayer = editableLayers._layers[Object.keys(editableLayers._layers).pop()]
            map.flyToBounds(areaPolygonLayer.getBounds());

            // 激活按钮
            areaButton.enable(true);

            // 第二次绘制时，删除第一次绘制的图层
            if (Object.keys(editableLayers._layers).length > 1) {
              for (var i = 0; i < Object.keys(editableLayers._layers).length - 1; i++) {
                map.removeLayer(editableLayers._layers[Object.keys(editableLayers._layers)[i]]);
              }
            }
          });
        }
        else if (type === 'bbox') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".bbox_btn").css('display', 'flex');
          $(".bbox_btn button").css('display', 'flex');
          bboxAdd.enable(false);
          bboxDelete.enable(false);

          removeAllLayers();

          L.control.zoom().setPosition('topright').addTo(map);
          var editableLayers = new L.FeatureGroup();
          map.addLayer(editableLayers);
          var options = {
            position: 'topright',
            draw: {
              polyline: {}, // 线
              polygon: false, // 面
              circle: false, // 圆
              rectangle: false, // 矩形
              marker: false, // 标记点
              circlemarker: false
            },
          };
          var drawControl = new L.Control.Draw(options);
          map.addControl(drawControl);
          map.on(L.Draw.Event.CREATED, function (e) {
            editableLayers.addLayer(e.layer);
            // 当前绘制的图层
            bboxLineLayer = editableLayers._layers[Object.keys(editableLayers._layers).pop()]
            map.flyToBounds(bboxLineLayer.getBounds());

            // 激活按钮
            bboxAdd.enable(true);

            // 第二次绘制时，删除第一次绘制的图层
            if (Object.keys(editableLayers._layers).length > 1) {
              for (var i = 0; i < Object.keys(editableLayers._layers).length - 1; i++) {
                map.removeLayer(editableLayers._layers[Object.keys(editableLayers._layers)[i]]);
              }
            }
          });
        }
        else if (type === 'center') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".center_btn").css('display', 'flex');

          removeAllLayers();

          centerPoints = turf.randomPoint(10, {bbox: [100, 25, 120, 40]});
          var centerPointsLayer = L.geoJSON(centerPoints).addTo(map);
          map.flyToBounds(centerPointsLayer.getBounds());
        }
        else if (type === 'destination') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".units").css('display', 'flex');
          $(".distance").css('display', 'flex');
          $(".bearing").css('display', 'flex');
          $(".destination_btn").css('display', 'flex');
          $(".destination_btn button").css('display', 'flex');
          unitsKendo.select(0);
          distanceKendo.value(200);
          destinationAdd.enable(true);
          destinationDelete.enable(false);

          removeAllLayers();

          var startIcon = L.icon({
            iconUrl: '../images/measurecalculate/start_trans.png',
            iconAnchor: [10, 10]
          });
          L.marker([30, 114], {icon: startIcon}).addTo(map);
          L.marker([30, 114]).addTo(map);
          map.flyTo([30, 114]);
        }
        else if (type === 'distance') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".units").css('display', 'flex');
          $(".distance_btn").css('display', 'flex');
          unitsKendo.select(0);

          removeAllLayers();

          distancePoint1 = turf.randomPoint(1, {bbox: [100, 25, 120, 40]});
          L.geoJSON(distancePoint1).addTo(map);
          distancePoint2 = turf.randomPoint(1, {bbox: [100, 25, 120, 40]});
          L.geoJSON(distancePoint2).addTo(map);
          distanceLineLayer = L.polyline([
            [
              distancePoint1.features[0].geometry.coordinates[1],
              distancePoint1.features[0].geometry.coordinates[0],
            ],
            [
              distancePoint2.features[0].geometry.coordinates[1],
              distancePoint2.features[0].geometry.coordinates[0],
            ]
          ]).addTo(map);
          map.flyToBounds(distanceLineLayer.getBounds());
        }
        else if (type === 'midpoint') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".midpoint_btn").css('display', 'flex');

          removeAllLayers();

          midpoint1 = turf.randomPoint(1, {bbox: [100, 25, 120, 40]});
          L.geoJSON(midpoint1).addTo(map);
          midpoint2 = turf.randomPoint(1, {bbox: [100, 25, 120, 40]});
          L.geoJSON(midpoint2).addTo(map);

          midpointLayer = L.polyline([
            [
              midpoint1.features[0].geometry.coordinates[1],
              midpoint1.features[0].geometry.coordinates[0],
            ],
            [
              midpoint2.features[0].geometry.coordinates[1],
              midpoint2.features[0].geometry.coordinates[0],
            ]
          ]);
          map.flyToBounds(midpointLayer.getBounds());
        }
        else if (type === 'square') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".square_btn").css('display', 'flex');
          $(".square_btn button").css('display', 'flex');
          squareAdd.enable(false);
          squareDelete.enable(false);

          removeAllLayers();

          L.control.zoom().setPosition('topright').addTo(map);
          var editableLayers = new L.FeatureGroup();
          map.addLayer(editableLayers);
          var options = {
            position: 'topright',
            draw: {
              polyline: false, // 线
              polygon: false, // 面
              circle: false, // 圆
              rectangle: {}, // 矩形
              marker: false, // 标记点
              circlemarker: false
            },
          };
          var drawControl = new L.Control.Draw(options);
          map.addControl(drawControl);
          map.on(L.Draw.Event.CREATED, function (e) {
            editableLayers.addLayer(e.layer);

            // 当前绘制的图层
            squareLayer = editableLayers._layers[Object.keys(editableLayers._layers).pop()]
            map.flyToBounds(squareLayer.getBounds());

            // 激活按钮
            squareAdd.enable(true);

            // 第二次绘制时，删除第一次绘制的图层
            if (Object.keys(editableLayers._layers).length > 1) {
              for (var i = 0; i < Object.keys(editableLayers._layers).length - 1; i++) {
                map.removeLayer(editableLayers._layers[Object.keys(editableLayers._layers)[i]]);
              }
            }

            squareBbox = [
              squareLayer._bounds._southWest.lng,
              squareLayer._bounds._southWest.lat,
              squareLayer._bounds._northEast.lng,
              squareLayer._bounds._northEast.lat,
            ]
          });
        }
        else if (type === 'greatCircle') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".greatCircle_btn").css('display', 'flex');

          removeAllLayers();

          L.marker([30, 114]).addTo(map);
          L.marker([-30, 20]).addTo(map);
          var greatCircleMarker = L.polyline([[30,114],[-30,20]])
          map.flyToBounds(greatCircleMarker.getBounds());
        }
        else if (type === 'bezierSpline') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".bezierSpline_btn").css('display', 'flex');
          $(".bezierSpline_btn button").css('display', 'flex');
          bezierSplineAdd.enable(false);
          bezierSplineDelete.enable(false);

          removeAllLayers();

          L.control.zoom().setPosition('topright').addTo(map);
          var editableLayers = new L.FeatureGroup();
          map.addLayer(editableLayers);
          var options = {
            position: 'topright',
            draw: {
              polyline: {}, // 线
              polygon: false, // 面
              circle: false, // 圆
              rectangle: false, // 矩形
              marker: false, // 标记点
              circlemarker: false
            },
          };
          var drawControl = new L.Control.Draw(options);
          map.addControl(drawControl);
          map.on(L.Draw.Event.CREATED, function (e) {
            editableLayers.addLayer(e.layer);
            // 当前绘制的图层
            bezierSimpleLineLayer = editableLayers._layers[Object.keys(editableLayers._layers).pop()]
            map.flyToBounds(bezierSimpleLineLayer.getBounds());

            // 激活按钮
            bezierSplineAdd.enable(true);

            // 第二次绘制时，删除第一次绘制的图层
            if (Object.keys(editableLayers._layers).length > 1) {
              for (var i = 0; i < Object.keys(editableLayers._layers).length - 1; i++) {
                map.removeLayer(editableLayers._layers[Object.keys(editableLayers._layers)[i]]);
              }
            }
          });
        }
        else if (type === 'buffer') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".units").css('display', 'flex');
          $(".steps").css('display', 'flex');
          $(".radius").css('display', 'flex');
          $(".buffer_btn").css('display', 'flex');
          $(".buffer_btn button").css('display', 'flex');
          unitsKendo.select(0);
          stepsKendo.value(50);
          radiusKendo.value(200);
          bufferAdd.enable(false);
          bufferDelete.enable(false);

          removeAllLayers();

          L.control.zoom().setPosition('topright').addTo(map);
          var editableLayers = new L.FeatureGroup();
          map.addLayer(editableLayers);
          var options = {
            position: 'topright',
            draw: {
              polyline: false, // 线
              polygon: false, // 面
              circle: false, // 圆
              rectangle: false, // 矩形
              marker: {}, // 标记点
              circlemarker: false
            },
          };
          var drawControl = new L.Control.Draw(options);
          map.addControl(drawControl);
          map.on(L.Draw.Event.CREATED, function (e) {
            editableLayers.addLayer(e.layer);
            // 当前绘制的图层
            bufferMarker = editableLayers._layers[Object.keys(editableLayers._layers).pop()]
            map.flyTo(bufferMarker._latlng);

            // 激活按钮
            bufferAdd.enable(true);

            // 第二次绘制时，删除第一次绘制的图层
            if (Object.keys(editableLayers._layers).length > 1) {
              for (var i = 0; i < Object.keys(editableLayers._layers).length - 1; i++) {
                map.removeLayer(editableLayers._layers[Object.keys(editableLayers._layers)[i]]);
              }
            }
          });
        }
        else if (type === 'circle') {
          $("#maptools > div").css('display', 'none');
          $("button").css('display', 'none');
          $(".type").css('display', 'flex');
          $(".units").css('display', 'flex');
          $(".steps").css('display', 'flex');
          $(".radius").css('display', 'flex');
          $(".circle_btn").css('display', 'flex');
          $(".circle_btn button").css('display', 'flex');
          unitsKendo.select(0);
          stepsKendo.value(50);
          stepsKendo.min(4);
          radiusKendo.value(200);
          circleAdd.enable(false);
          circleAdd.enable(false);

          removeAllLayers();

          L.control.zoom().setPosition('topright').addTo(map);
          var editableLayers = new L.FeatureGroup();
          map.addLayer(editableLayers);
          var options = {
            position: 'topright',
            draw: {
              polyline: false, // 线
              polygon: false, // 面
              circle: false, // 圆
              rectangle: false, // 矩形
              marker: {}, // 标记点
              circlemarker: false
            },
          };
          var drawControl = new L.Control.Draw(options);
          map.addControl(drawControl);
          map.on(L.Draw.Event.CREATED, function (e) {
            editableLayers.addLayer(e.layer);
            // 当前绘制的图层
            circleMarker = editableLayers._layers[Object.keys(editableLayers._layers).pop()]
            map.flyTo(circleMarker._latlng);

            // 激活按钮
            circleAdd.enable(true);

            // 第二次绘制时，删除第一次绘制的图层
            if (Object.keys(editableLayers._layers).length > 1) {
              for (var i = 0; i < Object.keys(editableLayers._layers).length - 1; i++) {
                map.removeLayer(editableLayers._layers[Object.keys(editableLayers._layers)[i]]);
              }
            }
          });
        }
      }

      function unitsOnChange() {
        units = $("#units").val();
      }


      // along
      $(".along_btn .add").on("click", function () {
        units = $("#units").val();
        distance = $("#distance").val();
        var along = turf.along(alongLine, distance, {units});
        alongPoint = L.geoJSON(along).addTo(map);
        alongAdd.enable(false);
        alongDelete.enable(true);
      });
      $(".along_btn .delete").on("click", function () {
        map.removeLayer(alongPoint);
        alongAdd.enable(true);
        alongDelete.enable(false);
      });

      // area
      $(".area_btn").on("click", function () {
        var areaPolygonArr = [];
        var areaPolygonLatLng = areaPolygonLayer._latlngs[0];
        for (var i = 0; i < areaPolygonLatLng.length; i++) {
          areaPolygonArr.push([areaPolygonLatLng[i].lng,areaPolygonLatLng[i].lat]);
        }
        areaPolygonArr.push([areaPolygonLatLng[0].lng,areaPolygonLatLng[0].lat]);
        var areaPolygon = turf.polygon([areaPolygonArr]);
        var area = turf.area(areaPolygon);
        areaPolygonLayer.bindPopup(`此图层面积为${area}平方米`).openPopup();
      });

      // bbox
      $(".bbox_btn .add").on("click", function () {
        var bboxLineArr = [];
        var bboxLineLatLng = bboxLineLayer._latlngs;
        for (var i = 0; i < bboxLineLatLng.length; i++) {
          bboxLineArr.push([bboxLineLatLng[i].lng,bboxLineLatLng[i].lat]);
        }
        var bboxLine = turf.lineString(bboxLineArr);
        var bbox = turf.bbox(bboxLine);
        var bboxPolygon = turf.bboxPolygon(bbox);
        bboxBoundsLayer = L.geoJSON(bboxPolygon, {color: 'red'}).addTo(map);
        map.flyToBounds(bboxBoundsLayer.getBounds());
        bboxAdd.enable(false);
        bboxDelete.enable(true);
      });
      $(".bbox_btn .delete").on("click", function () {
        map.removeLayer(bboxBoundsLayer);
        bboxAdd.enable(true);
        bboxDelete.enable(false);
      });

      // center
      $(".center_btn").on("click", function () {
        var centerPoint = turf.center(centerPoints);
        L.marker([
          centerPoint.geometry.coordinates[1],
          centerPoint.geometry.coordinates[0]
        ], {
          icon: centerPointIcon
        }).addTo(map);
      });

      // destination
      $(".destination_btn .add").on("click", function () {
        var point = turf.point([114, 30]);
        units = $("#units").val();
        distance = $("#distance").val();
        bearing = $("#bearing").val();
        var destination = turf.destination(point, distance, bearing, {units});
        destinationPoint = L.geoJSON(destination).addTo(map);
        destinationAdd.enable(false);
        destinationDelete.enable(true);
      });
      $(".destination_btn .delete").on("click", function () {
        map.removeLayer(destinationPoint);
        destinationAdd.enable(true);
        destinationDelete.enable(false);
      });

      // distance
      $(".distance_btn").on("click", function () {
        units = $("#units").val();
        var chineseUnits = null;
        if (units === 'kilometers') {
          chineseUnits = '千米';
        } else if (units === 'miles') {
          chineseUnits = '英里';
        } else if (units === 'degrees') {
          chineseUnits = '度';
        } else if (units === 'radians') {
          chineseUnits = '弧度';
        }
        var from = turf.point(distancePoint1.features[0].geometry.coordinates);
        var to = turf.point(distancePoint2.features[0].geometry.coordinates);
        var distance = turf.distance(from, to, {units});
        distanceLineLayer.bindPopup(`两点相距${distance}${chineseUnits}`).openPopup();
      });

      // midpoint
      $(".midpoint_btn").on("click", function () {
        var point1 = turf.point(midpoint1.features[0].geometry.coordinates);
        var point2 = turf.point(midpoint2.features[0].geometry.coordinates);
        var midpoint = turf.midpoint(point1, point2);
        L.marker([
          midpoint.geometry.coordinates[1],
          midpoint.geometry.coordinates[0]
        ], {
          icon: centerPointIcon
        }).addTo(map);
      });

      // square
      $(".square_btn .add").on("click", function () {
        var squared = turf.square(squareBbox);
        squareBoundsLayer = L.polygon([
          [squared[1],squared[0]],
          [squared[1],squared[2]],
          [squared[3],squared[2]],
          [squared[3],squared[0]],
        ], {color: 'red'}).addTo(map);
        map.flyToBounds(squareBoundsLayer.getBounds());
        squareAdd.enable(false);
        squareDelete.enable(true);
      });
      $(".square_btn .delete").on("click", function () {
        map.removeLayer(squareBoundsLayer);
        squareAdd.enable(true);
        squareDelete.enable(false);
      });

      // greatCircle
      $(".greatCircle_btn").on("click", function () {
        var start = turf.point([114, 30]);
        var end = turf.point([20, -30]);
        var greatCircle = turf.greatCircle(start, end);
        L.geoJSON(greatCircle, {color: 'red'}).addTo(map);
      });

      // bezierSpline
      $(".bezierSpline_btn .add").on("click", function () {
        var bezierSimpleLineArr = [];
        var bezierSimpleLineLatLng = bezierSimpleLineLayer._latlngs;
        for (var i = 0; i < bezierSimpleLineLatLng.length; i++) {
          bezierSimpleLineArr.push([bezierSimpleLineLatLng[i].lng,bezierSimpleLineLatLng[i].lat]);
        }
        var bezierSimpleLine = turf.lineString(bezierSimpleLineArr);
        var curved = turf.bezierSpline(bezierSimpleLine);
        bezierLineLayer = L.geoJSON(curved, {color: 'red'}).addTo(map);
        bezierSplineAdd.enable(false);
        bezierSplineDelete.enable(true);
      });
      $(".bezierSpline_btn .delete").on("click", function () {
        map.removeLayer(bezierLineLayer);
        bezierSplineAdd.enable(true);
        bezierSplineDelete.enable(false);
      });

      // buffer
      $(".buffer_btn .add").on("click", function () {
        var point = turf.point([
          bufferMarker._latlng.lng,
          bufferMarker._latlng.lat
        ]);
        units = $("#units").val();
        steps = Number.parseFloat($("#steps").val());
        radius = $("#radius").val();
        var buffered = turf.buffer(point, radius, {units,steps});
        bufferLayer = L.geoJSON(buffered, {color: 'red'}).addTo(map);
        map.flyToBounds(bufferLayer.getBounds());
        bufferAdd.enable(false);
        bufferDelete.enable(true);
      });
      $(".buffer_btn .delete").on("click", function () {
        map.removeLayer(bufferLayer);
        bufferAdd.enable(true);
        bufferDelete.enable(false);
      });

      // circle
      $(".circle_btn .add").on("click", function () {
        var center = [
          circleMarker._latlng.lng,
          circleMarker._latlng.lat
        ];
        units = $("#units").val();
        steps = Number.parseFloat($("#steps").val());
        radius = $("#radius").val();
        var circle = turf.circle(center, radius, {units,steps});
        circleLayer = L.geoJSON(circle, {color: 'red'}).addTo(map);
        map.flyToBounds(circleLayer.getBounds());
        circleAdd.enable(false);
        circleDelete.enable(true);
      });
      $(".circle_btn .delete").on("click", function () {
        map.removeLayer(circleLayer);
        circleAdd.enable(true);
        circleDelete.enable(false);
      });

    });
  }
</script>
</body>
</html>
```

