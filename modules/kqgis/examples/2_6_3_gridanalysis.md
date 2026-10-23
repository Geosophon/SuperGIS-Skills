# 2_6_3_gridanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/2_6_3_gridanalysis.html`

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
    .grid_analysis {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 350px;
      height: 230px;
    }
    #maptools {
      display: flex;
      flex-direction: column;
    }
    #maptools div {
      width: 350px;
      display: flex;
      justify-content: space-around;
      align-items: center;
      margin-top: 10px;
    }
    #maptools div > span:nth-of-type(1) {
      display: flex;
      justify-content: flex-end;
      width: 155px;
      padding: 10px;
    }
    #maptools > div button {
      width: 173px;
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

    L.Control.GridAnalysis = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'grid_analysis');
        var template = `<div id="maptools">
                            <div>
                                <span>格网分析类型</span>
                                <input id="type" type="text">
                            </div>
                            <div>
                                <span>单元格网大小</span>
                                <input id="cellSide" type="text">
                            </div>
                            <div>
                                <span>格网单元大小单位</span>
                                <input id="units" type="text">
                            </div>
                            <div>
                                <span>是否以三角形的形式返回</span>
                                <input id="triangles" type="text">
                            </div>
                            <div>
                                <button id="add">创建格网</button>
                                <button id="delete">清除格网</button>
                            </div>
                        </div>
                        `;
        setTimeout(function () {
          $(".grid_analysis").append(template);
        });

        return control_html;
      },

    });
    L.control.gridAnalysis = function(opts) {
      return new L.Control.GridAnalysis(opts);
    };
    L.control.gridAnalysis({ position: 'topleft' }).addTo(map);


    setTimeout(function () {
      // 初始化kendo控件
      $("#type").kendoDropDownList({
        dataSource: [
          { text: '蜂巢格网', value: 'hexGrid' },
          { text: '点格网', value: 'pointGrid' },
          { text: '方形格网', value: 'squareGrid' },
          { text: '三角格网', value: 'triangleGrid' },
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: typeOnChange
      }).data('kendoDropDownList');
      $("#cellSide").kendoNumericTextBox({
        value: 50,
        change: cellSideChange
      }).data("kendoNumericTextBox");
      $("#units").kendoDropDownList({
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
      var trianglesList = $("#triangles").kendoDropDownList({
        dataSource: [
          { text: '是', value: 'true' },
          { text: '否', value: 'false' },
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: trianglesOnChange
      }).data('kendoDropDownList');
      var addButton = $("#add").kendoButton({
        enable: false
      }).data("kendoButton");
      var deliteButton = $("#delete").kendoButton({
        enable: false
      }).data("kendoButton");

      L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);

      // 添加绘制点控件，绘制targetPoint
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

      var type = $("#type").val();
      var cellSide = $("#cellSide").val();
      var units = $("#units").val();
      var triangles = $("#triangles").val();
      var bbox = null;

      function typeOnChange() {
        type = $("#type").val();
        if (type !== 'hexGrid') {
          trianglesList.setDataSource([]);
        } else {
          trianglesList.setDataSource([
            { text: '是', value: 'true' },
            { text: '否', value: 'false' },
          ]);
          trianglesList.select(0);
        }
      }

      function cellSideChange() {
        cellSide = $("#cellSide").val();
      }

      function unitsOnChange() {
        units = $("#units").val();
      }

      function trianglesOnChange() {
        triangles = $("#triangles").val();
      }

      // 监听绘制事件
      map.on(L.Draw.Event.CREATED, function (e) {
        var gridLayer = null;
        editableLayers.addLayer(e.layer);
        // 第二次绘制时，删除第一次绘制的图层
        var targetLayer = editableLayers._layers;
        var targetLayerArr = Object.keys(targetLayer);
        if (targetLayerArr.length > 1) {
          for (var i = 0; i < targetLayerArr.length - 1; i++) {
            map.removeLayer(targetLayer[targetLayerArr[i]]);
          }
        }

        bbox = [e.layer._bounds._southWest.lng, e.layer._bounds._southWest.lat,e.layer._bounds._northEast.lng, e.layer._bounds._northEast.lat]

        if (bbox) {
          addButton.enable(true);
        }

        $("#add").on("click", function () {
          if (type === 'hexGrid') {
            var hexgrid = turf.hexGrid(bbox, cellSide, {units,triangles});
            gridLayer = L.geoJSON(hexgrid, {color: 'orangered'}).addTo(map);
            map.flyToBounds(gridLayer.getBounds());
          }
          else if (type === 'pointGrid') {
            var grid = turf.pointGrid(bbox, cellSide, {units});
            gridLayer = L.geoJSON(grid, {color: 'orangered'}).addTo(map);
            map.flyToBounds(gridLayer.getBounds());
          }
          else if (type === 'squareGrid') {
            var squareGrid = turf.squareGrid(bbox, cellSide, {units});
            gridLayer = L.geoJSON(squareGrid, {color: 'orangered'}).addTo(map);
            map.flyToBounds(gridLayer.getBounds());
          }
          else if (type === 'triangleGrid') {
            var triangleGrid = turf.triangleGrid(bbox, cellSide, {units});
            gridLayer = L.geoJSON(triangleGrid, {color: 'orangered'}).addTo(map);
            map.flyToBounds(gridLayer.getBounds());
          }

          addButton.enable(false);
          deliteButton.enable(true);
        });

        $("#delete").on("click", function () {
          map.removeLayer(gridLayer);
          addButton.enable(true);
          deliteButton.enable(false);
        });
      });

    });
  }
</script>
</body>
</html>
```

