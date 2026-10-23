# 3_3_7_netanalysistravelingsaleman

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_3_7_netanalysistravelingsaleman.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,extramarkers,snakeanim"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/demo_setting.js"></script>

    <style>
        #maptools {
            margin: 8px 7px;
            position: absolute;
            left: 0px;
            top: 0px;
            font-size: 12px;
            z-index: 99999;
        }

        #maptools #analysis {
            box-shadow: 2px 2px 2px #888888;
        }

    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="maptools">
    <button id="analysis">旅行商分析</button>
</div>
<div id="notification"></div>

<script type="text/javascript">
  function onload() {

    // 设置resolutions
    var res = [];
    for (var i = 0; i < 18; i++) {
      res.push(156543.03392828687 / (Math.pow(2, i)));
    }

    // 初始化地图
    map = L.map('map', {
      zoomControl: false,
      center: [26.635, 106.71],
      zoom: 13,
      crs: new L.Proj.CRS("EPSG:3857",
          {
            origin: [-20037508.3427892, 20037508.3427892],
            resolutions: res,
            bounds: L.bounds([-20037508.3427892, -20037508.3427892], [20037508.3427892, 20037508.3427892])
          })
    });

    // 添加天地图 矢量图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "img",
      attribution: null
    }).addTo(map);

    // 加载道路图层
    var roadUrl = service_ip + "/KQGis/rest/services/daolu/MapServer/export";
    L.kqmap.mapping.singleKanqLayer(roadUrl,
        {
          layers: 1,
          style: "default",
          format: "image/png",
          transparent: true,
        }
    ).addTo(map);

    // 加载路径图层
    let routeGroup = L.layerGroup([]);
    map.addLayer(routeGroup);

    // 标记起点 终点 途经点
    let originIcon = L.ExtraMarkers.icon({
      icon: 'fa-number',
      markerColor: 'green',
      shape: 'square',
      prefix: 'fa',
      number: '起',
    });

    let destinationIcon = L.ExtraMarkers.icon({
      icon: 'fa-number',
      markerColor: 'blue',
      shape: 'square',
      prefix: 'fa',
      number: '终',
    });

    L.marker([26.66714615604381, 106.70522294048683], {icon: originIcon}).addTo(map);           // 起点
    L.marker([26.646562893125036, 106.73715322894152], {icon: destinationIcon}).addTo(map);     // 终点

    let middlePoints = [
        [106.67299142289578,26.629878310278006],
        [106.70386740937317,26.616152068873767],
        [106.72977311510056,26.62018936980286],
        [106.73715322894152,26.646562893125036]
    ];

    for (let i = 0; i < middlePoints.length; ++i) {
      let middlePoint = middlePoints[i];
      let iconOptions = {
        icon: 'fa-number',
        markerColor: 'blue',
        shape: 'square',
        prefix: 'fa',
      };
      iconOptions.number = '途' + (i + 1);
      let middleIcon = L.ExtraMarkers.icon(iconOptions);

      L.marker([middlePoint[1], middlePoint[0]], {icon: middleIcon}).addTo(map);        // 途经点
    }

    // 初始化分析按钮
    $("#analysis").kendoButton({
      click: async function () {
        let url = service_ip + "/KQGis/rest/services/daolu/networkserver/tsp";
        let options = {
          layerId: 1,
          origin: "106.70522294048683,26.66714615604381",
          destination: "106.73715322894152,26.646562893125036",
          middlepoint: "106.67299142289578,26.629878310278006,106.70386740937317,26.616152068873767,106.72977311510056,26.62018936980286",
          barrierpoints: '',
          avoidareas: '',
          mode: 0,
          geoSRS: "EPSG:4326",
          outSRS: "EPSG:4326",
        };

        let data = JSON.parse(await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options)));

        routeGroup.clearLayers();
        if (data.resultcode === "success") {
          // 绘制路径
          let latlngs = _getLatlngsFromData(data);
          let path = L.polyline(latlngs);
          routeGroup.addLayer(path);
          path.snakeIn();

          // 绘制结点
          let nodes = _getNodesFromData(data);
          var popupOptions = {minWidth: "80", closeButton: false};
          var nodeIcon = L.icon({
            iconUrl: "../data/images/node.png",
            iconSize: [24, 24], // size of the icon
            iconAnchor: [12, 12], // point of the icon which will correspond to marker's location
            popupAnchor: [0, -6], // point from which the popup should open relative to the iconAnchor
          });

          for (let i = 1; i < nodes.length; ++i) {
            routeGroup.addLayer(L.marker(nodes[i].coordinate, {icon: nodeIcon}).bindPopup(_popupTemplateHtml(nodes[i].direction, nodes[i].distance), popupOptions));
          }
        } else {
          var notification = $("#notification").kendoNotification({
            autoHideAfter: 2000,
            position: {
              pinned: true,
              bottom: 12,
              right: 12
            },

            stacking: "up",
            templates: [{ type: "info", template: `<div>#= message #</div>` } ]
          }).data("kendoNotification");

          setTimeout(function () {
            notification.show({
              message: "旅行商分析错误"
            }, "info");
          }, 500);
        }
      }
    }).data("kendoButton");

    // 格式化返回结果，用于适应不同的动画效果
    function _getLatlngsFromData(data) {
      let latlngs = [];
      let paths = data.result.paths ? data.result.paths : [];

      for (let i = 0; i < paths.length; ++i) {
        let features = paths[i].segments.features;

        for (let j = 0; j < features.length; ++j) {
          let coordinates = features[j].geometry.coordinates;

          for (let k = 0; k < coordinates.length; ++k) {
            latlngs.push(new L.LatLng(coordinates[k][1], coordinates[k][0]));
          }
        }
      }

      return latlngs;
    }

    // 得到结点信息
    function _getNodesFromData(data) {
      let nodes = [];
      let paths = data.result.paths ? data.result.paths : [];

      for (let i = 0; i < paths.length; ++i) {
        let features = paths[i].segments.features;

        for (let j = 0; j < features.length; ++j) {
          let coordinates = features[j].geometry.coordinates;

          nodes.push({
            coordinate: [coordinates[0][1], coordinates[0][0]],
            direction: features[j].properties.direction,
            distance: Number(features[j].properties.length).toFixed(2),
          })
        }
      }
      return nodes;
    }

    // 弹出信息模板
    function _popupTemplateHtml(direction, distance) {
      let elemTips = `<div style='font-weight: bold; font-size: 13px; margin-bottom: 4px'>到下一个拐点</div>`;
      let elemDirection = `<div style='margin-bottom: 4px'>方向: ${direction}</div>`;
      let elemDistance = `<div>距离: ${distance}米</div>`;

      return "<div>" + elemTips + elemDirection + elemDistance + "</div>";
    }
  }
</script>
</body>
</html>
```

