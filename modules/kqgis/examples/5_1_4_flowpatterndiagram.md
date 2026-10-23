# 5_1_4_flowpatterndiagram

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_1_4_flowpatterndiagram.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="papaparse,canvas-flow-map"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>

    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <!-- load animation tweening lib requirement for CanvasFlowMapLayer -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tween.js/17.2.0/Tween.min.js"></script>

    <style>
        .flow-pattern {
            width: 160px;
            height: 420px;
            color: white;
            opacity: 0.8;
            border-radius: 4px;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            padding: 10px;
        }

        .flow-pattern .k-dropdown {
            margin-bottom: 11px;
        }

        .flow-pattern p {
            margin-bottom: 4px;
        }

        .flow-pattern .k-link-increase {
            margin-top: 3px;
        }

        .flow-pattern .k-dropdown-wrap span {
            height: 32px;
            line-height: 32px;
        }

        .btn {
            width: 160px;
            height: 32px;
            margin-bottom: 8px;
        }

        .button-primary {
            color: #fff;
            border-color: #3f51b5;
            background-color: #3f51b5;
            box-shadow: 0 2px 6px 0 rgba(0, 0, 0, .2);
        }

    </style>

</head>
<body onload="onload()">

<div id="map"></div>

<div class="flow-pattern">
    <div class="relationships">
        <p>起点图层与终点图层的关系</p>
        <button id='one-to-many' class='button-primary btn' value="0">一对多</button>
        <button id='many-to-one' class='btn' value="1">多对一</button>
        <button id='one-to-one' class='btn'  value="2">一对一</button>
    </div>

    <div class="animation-properties">
        <p>动画属性</p>
        <button id='pathAnimationButton' class="btn">暂停</button>
        <input id='pathAnimationStyleSelect' class="btn">
        <input id='pathAnimationDurationInput' style=" width: 130px; height: 32px; margin-right: 4px"> ms

    </div>

    <div class="path-properties">
        <p>交互方式与路径选择模式</p>
        <input id="userInteractionSelect" class="btn">
        <input id="pathSelectionTypeSelect" class="btn">
    </div>
</div>

<script type="text/javascript">
  function onload() {

    // 初始化地图
    var map = L.map('map', {
      center: [28.90, 80.40],
      zoom: 3,
      zoomControl: false,
    });

    // 添加智图 矢量图层 午夜蓝
    L.kqmap.mapping.geoqTileLayer({
      layerType: "ChinaOnlineStreetPurplishBlue",
    }).addTo(map);

    L.Control.FlowPattern = L.Control.extend({
      onAdd: function (map) {

        $(".flow-pattern .relationships button").click(function (evt) {
          $(this).addClass("button-primary").siblings().removeClass("button-primary");

          layersArray.forEach(function (layer) {
            if (layer.options.customLayerId === Number(evt.target.value)) {
              map.addLayer(layer);
            } else {
              map.removeLayer(layer);
            }
          });

          layerListenerChange($("#userInteractionSelect").data("kendoDropDownList").value());
        });

        $("#pathAnimationButton").click(function (evt) {
          if (evt.target.innerHTML === '暂停') {
            evt.target.classList.add('button-primary');
            evt.target.innerHTML = '播放';
          } else {
            evt.target.classList.remove('button-primary');
            evt.target.innerHTML = '暂停';
          }

          layersArray.forEach(function(layer) {
            if (layer.options.animationStarted) {
              layer.stopAnimation();
            } else {
              layer.playAnimation();
            }
          });
        });

        $("#pathAnimationStyleSelect").kendoDropDownList({
          dataTextField: "text",
          dataValueField: "value",
          dataSource: [],

          change: function (evt) {
            var optionValueToArray = evt.sender.value().split(',');
            var easingFamily = optionValueToArray[0];
            var easingType = optionValueToArray[1];

            layersArray.forEach(function (layer) {
              layer.setAnimationEasing(easingFamily, easingType);
            });
          },

          index: 0,
        });

        $("#userInteractionSelect").kendoDropDownList({
          dataTextField: "text",
          dataValueField: "value",
          dataSource: [
            {text: "点击", value: "click"},
            {text: "悬停", value: "mouseover"},
          ],

          change: function (e) {
            layerListenerChange(e.sender.value());
          },

          index: 0,
        });

        $("#pathSelectionTypeSelect").kendoDropDownList({
          dataTextField: "text",
          dataValueField: "value",
          dataSource: [
            {text: "新建", value: "SELECTION_NEW"},
            {text: "增加", value: "SELECTION_ADD"},
            {text: "删除", value: "SELECTION_SUBTRACT"},
          ],

          index: 0,
        });

        $("#pathAnimationDurationInput").kendoNumericTextBox({
          format: "n0",
          value: 2000,
          step: 100,
          min: 500,
          max: 10000,

          change: function () {
            let self = this;
            layersArray.forEach(function(layer) {
              layer.setAnimationDuration(self.value());
            });
          }
        });

        L.DomEvent.disableClickPropagation($(".flow-pattern")[0]);

        return $(".flow-pattern")[0];
      },
    });

    L.control.flowPattern = function (opts) {
      return new L.Control.FlowPattern(opts);
    }

    L.control.flowPattern({position: 'bottomright'}).addTo(map);


    // 创建flow pattern图层
    var layersArray = [];
    createCanvasFlowmapLayer('../data/flow_pattern/Flowmap_Cities_one_to_many.csv', 0, true);
    createCanvasFlowmapLayer('../data/flow_pattern/Flowmap_Cities_many_to_one.csv', 1);
    createCanvasFlowmapLayer('../data/flow_pattern/Flowmap_Cities_one_to_one.csv', 2);

    function createCanvasFlowmapLayer(csvFilePath, customLayerId, doOneTimeDemoSetup) {
      Papa.parse(csvFilePath, {
        download: true,
        header: true,
        dynamicTyping: true,
        skipEmptyLines: true,
        complete: function (results) {

          var geoJsonFeatureCollection = {
            type: 'FeatureCollection',
            features: results.data.map(function (datum) {
              return {
                type: 'Feature',
                geometry: {
                  type: 'Point',
                  coordinates: [datum.s_lon, datum.s_lat]
                },
                properties: datum
              }
            })
          };

          var demoLayer = L.canvasFlowmapLayer(geoJsonFeatureCollection, {
            originAndDestinationFieldIds: {
              originUniqueIdField: 's_city_id',
              originGeometry: {
                x: 's_lon',
                y: 's_lat'
              },
              destinationUniqueIdField: 'e_city_id',
              destinationGeometry: {
                x: 'e_lon',
                y: 'e_lat'
              }
            },
            pathDisplayMode: 'selection',
            animationStarted: true,
            animationEasingFamily: 'Cubic',
            animationEasingType: 'In',
            animationDuration: 2000,
            customLayerId: customLayerId
          });

          layersArray.push(demoLayer);

          if (doOneTimeDemoSetup) {
            demoLayer.addTo(map);

            layerListenerChange($("#userInteractionSelect").data("kendoDropDownList").value());

            // immediately select an origin point for Bezier path display,
            // instead of waiting for the first user click event to fire
            demoLayer.selectFeaturesForPathDisplayById('s_city_id', 642, true, 'SELECTION_NEW');

            // populate animation easing options for select drop-down
            var tweenEasingFamilies = demoLayer.getAnimationEasingOptions();

            var dataSource = [];
            var searchValue = "";

            Object.keys(tweenEasingFamilies).forEach(function (family) {
              tweenEasingFamilies[family].types.forEach(function (type) {
                var option = {};
                option.value = family + ',' + type;
                option.text = (type === 'None') ? family : (family + ', ' + type);

                if (family === demoLayer.options.animationEasingFamily && type === demoLayer.options.animationEasingType) {
                  searchValue = option.text;
                }

                dataSource.push(option);
              });
            });

            var pathAnimationStyleSelect = $("#pathAnimationStyleSelect").data("kendoDropDownList");
            pathAnimationStyleSelect.setDataSource(dataSource);
            pathAnimationStyleSelect.search(searchValue);
          }
        }
      });
    }

    function layerListenerChange(value) {
      if (value === 'click') {
        layersArray.forEach(function (layer) {
          layer.off('mouseover', handleLayerInteraction);
          layer.off('click', handleLayerInteraction);
          layer.on('click', handleLayerInteraction);
        });
      } else {
        layersArray.forEach(function (layer) {
          layer.off('click', handleLayerInteraction);
          layer.off('mouseover', handleLayerInteraction);
          layer.on('mouseover', handleLayerInteraction);
        });
      }
    }

    function handleLayerInteraction(e) {
      if (e.sharedOriginFeatures.length) {
        e.target.selectFeaturesForPathDisplay(e.sharedOriginFeatures, pathSelectionTypeSelect.value);
      }
      if (e.sharedDestinationFeatures.length) {
        e.target.selectFeaturesForPathDisplay(e.sharedDestinationFeatures, pathSelectionTypeSelect.value);
      }
    }
  }

</script>
</body>
</html>
```

