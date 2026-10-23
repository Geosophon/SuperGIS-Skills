# 3_3_8_netanalysistrace

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_3_8_netanalysistrace.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="fontawesome,antpath,extramarkers"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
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

        #maptools #analysis {
            box-shadow: 2px 2px 2px #888888;
        }

    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="maptools">
    <button id="analysis">追溯分析</button>
</div>
<div id="notification"></div>

<script type="text/javascript">
  function onload() {

    // 设置resolutions
    var res = [];
    for (var i = 0; i < 18; i++) {
      res.push(156543.03392799987 / (Math.pow(2, i)));
    }

    // 初始化地图
    map = L.map('map', {
      zoomControl: false,
      center: [29.749130176343395, 113.59996684318257],
      zoom: 8,
      crs: new L.Proj.CRS("EPSG:3857",
          {
            origin: [-20037508.3427892, 20037508.3427892],
            resolutions: res,
            bounds: L.bounds([-20037508.3427892, -20037508.3427892], [20037508.3427892, 20037508.3427892])
          })
    });

    // 添加天地图 矢量图层
    L.kqmap.mapping.tiandituTileLayer({
      layerType: "ter",
      attribution: null
    }).addTo(map);

    // 加载道路图层
    var riverUrl = "http://YOUR_KQGIS_HOST:20259/KQGis/rest/services/heliu/MapServer/export";
    L.kqmap.mapping.singleKanqLayer(riverUrl,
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

    L.marker([30.449130176343395, 114.19996684318257], {icon: originIcon}).addTo(map);       // 起点

    let barrierPoints = [
      [113.64854987511323,30.00667287292687],
      [113.0020610159975,29.291493340127218]
    ];

    for (let i = 0; i < barrierPoints.length; ++i) {
      let barrierPoint = barrierPoints[i];

      let iconOptions = {
        icon: 'fa-number',
        markerColor: 'red',
        shape: 'square',
        prefix: 'fa',
      };
      iconOptions.number = '障' + (i + 1);
      let barrierIcon = L.ExtraMarkers.icon(iconOptions);

      L.marker([barrierPoint[1], barrierPoint[0]], {icon: barrierIcon}).addTo(map);        // 途经点
    }

    // 初始化分析按钮
    $("#analysis").kendoButton({
      click: async function () {
        let url = "http://YOUR_KQGIS_HOST:20259/KQGis/rest/services/heliu/networkserver/traceback";
        let options = {
          layerId: 1,
          origin: "114.19996684318257,30.449130176343395",
          destination: "",
          middlepoint: "",
          barrierpoints: '113.64854987511323,30.00667287292687,113.0020610159975,29.291493340127218',
          avoidareas: '',
          mode: 0,
          geoSRS: "EPSG:4326",
          outSRS: "EPSG:4326",
        };

        let data = JSON.parse(await KQCommon.NetworkTools.httpPostAsync(url, KQCommon.NetworkTools.getParamString(options)));

        routeGroup.clearLayers();
        if (data.resultcode === "success") {
          // 绘制路径
          let features = _getFeaturesFromData(data);
          let tracebackPathOptions = _tracebackPathOptions();

          for (let i = 0; i < features.length; ++i) {
            let path = L.polyline.antPath(features[i], tracebackPathOptions);
            routeGroup.addLayer(path);
          };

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
              message: "追溯分析错误"
            }, "info");
          }, 500);
        }
      }
    }).data("kendoButton");

    // 格式化返回结果，用于适应不同的动画效果
    function _getFeaturesFromData(data) {
      let resFeatures = [];
      let paths = data.result.paths ? data.result.paths : [];

      for (let i = 0; i < paths.length; ++i) {
        let features = paths[i].segments.features;

        for (let j = 0; j < features.length; ++j) {
          let feature = [];
          let coordinates = features[j].geometry.coordinates;

          for (let k = 0; k < coordinates.length; ++k) {
            feature.push(new L.LatLng(coordinates[k][1], coordinates[k][0]));
          }

          resFeatures.push(feature);
        }
      }

      return resFeatures;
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

    // 追溯分析 path样式选项
    function _tracebackPathOptions() {
      return {
        "delay": 400,
        "dashArray": [10, 20],
        "weight": 5,
        "color": "#0000FF",
        "pulseColor": "#FFFFFF",
        "paused": false,
        "reverse": false,
        "hardwareAccelerated": true,
      }
    }
  }
</script>
</body>
</html>
```

