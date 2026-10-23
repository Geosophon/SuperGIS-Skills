# 4_7_2_streamaggregationanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/4_7_2_streamaggregationanalysis.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
  <script type="text/javascript" include="leaflet.easybutton,fontawesome,rotatedmarker,canvas-markers"
    src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
  <script src="../js/kqcloud.api.js"></script>
  <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
  <link rel="stylesheet" href="../css/demo.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css" />
  <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css" />
  <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
  <script src="../js/tools.js"></script>
  <script src="../js/kqcloudlib/stomp.js"></script>
  <script src="../js/terraformer.js"></script>
  <script src="../js/terraformer-wkt-parser.min.js"></script>
  <link rel="stylesheet" href="../css/loading.css">
  <style>
    .attr {
      padding: 6px 8px;
      font: 14px/16px Arial, Helvetica, sans-serif;
      color: white;
      opacity: 0.8;
      background-color: #0C0C0C;
      box-shadow: 2px 2px 2px #888888;
      border-radius: 5px;
      width: 300px;
    }

    #maptools {
      display: flex;
      flex-direction: column;
    }

    #maptools div {
      height: 70px;
      width: 300px;
      display: flex;
      flex-direction: column;
      justify-content: space-around;
      align-items: center;
    }

    #maptools div>span:nth-of-type(1) {
      width: 100%;
      padding: 10px;
    }

    #maptools div>span:nth-of-type(2) {
      width: 100%;
    }

    #maptools input {
      padding-left: 2px;
      color: white;
      background-color: #0C0C0C;
      border-radius: 4px;
      border: 1px solid white;
      width: 294px;
      height: 30px;
      line-height: 30px;
    }

    #act {
      margin: 10px 0;
    }

    .k-notification-info {
      background-color: rgba(0, 0, 0, 0.5);
      border: none;
      padding: 8px 12px;
    }

    .my-div-icon {
      color: white;
      font-weight: bold;
      text-align: center;
      line-height: 75px;
    }
  </style>
</head>

<body onload="onload()">

  <div id="map"></div>
  <div id="notification"></div>
  <div id="loading" style="display: none">
    <div class="loading-container">
      <p class="loadingText">Loading</p>
    </div>
  </div>

  <script type="text/javascript">
    function onload() {
      var aggLayer;
      var colorRamp = gradient('#0082FF', '#FF4A66', 5);//生成渐变色带


      function onChange() {
        if (aggLayer) {
          aggLayer.remove();
          aggLayer = null;
          textGroup.clearLayers();
        }
      };

      function style(feature) {
        //计算渐变颜色
        let index = 0;
        let count = feature.geometry.count;
        let max = feature.geometry.max;
        let min = feature.geometry.min;
        let step = feature.geometry.step;
        if (count === max) {
          index = 4;
        } else if (count === min) {
          index = 0;
        } else {
          index = Math.floor((count - min) / step);
        }

        return {
          weight: 1,
          color: colorRamp[index],
          opacity: 0.8,
          fillColor: colorRamp[index],
          fillOpacity: 0.8
        };
      }

      function onEachFeature(feature, layer) {
        //添加文字
        let icon = L.divIcon({
          html: feature.count,
          className: 'my-div-icon',
          iconSize: 75
        });
        L.marker(layer.getBounds().getCenter(), { icon: icon }).addTo(textGroup);
      }
      // 初始化地图
      var map = L.map('map', {
        center: [30.6838, 104.0788],
        zoom: 12,
        maxZoom: 15,
        zoomControl: false,
        crs: L.CRS.TianDiTu_WGS84CRS
      });

      var layergroup = L.layerGroup().addTo(map);
      var textGroup = L.layerGroup().addTo(map);
      // 添加天地图中文矢量注记
      L.kqmap.mapping.tiandituTileLayer({ layerType: "vec", isDegree: true }).addTo(layergroup);
      L.kqmap.mapping.tiandituTileLayer({ layerType: "cva", isDegree: true }).addTo(layergroup);



      L.Control.AttributeQuery = L.Control.extend({
        onAdd: function (map) {
          var control_html = L.DomUtil.create('div', 'attr');
          var template = `<div id="maptools">
                            <div>
                                <span>实时流服务</span>                               
                                <input type="text" value="滴滴小车" readonly>
                            </div>                           
                            <div>
                                <span>聚合图形类型</span>                               
                                <input id="filter" type="text" >
                            </div>                          
                            <button id="act">分析</button>
                        </div>
                        `;

          setTimeout(function () {
            $(".attr").append(template);
          });

          return control_html;
        },

      });
      L.control.attributeQuery = function (opts) {
        return new L.Control.AttributeQuery(opts);
      };
      L.control.attributeQuery({ position: 'topleft' }).addTo(map);

      var num = 0;
      setTimeout(function () {
        // 初始化kendo容器 
        $("#filter").kendoDropDownList({
          dataSource: [
            { text: '六边形', value: 'hexagon' },
            { text: '四边形', value: 'square' },

          ],
          dataTextField: "text",
          dataValueField: "value",
          index: 0,
          change: onChange
        }).data('kendoDropDownList');

        $("#act").kendoButton({
          click: function () {
            $("#loading").css("display", "block");
            if (aggLayer) {
              aggLayer.remove();
              aggLayer = null;
              textGroup.clearLayers();
            }

            let bounds = map.getBounds();
            let currentExtent = [bounds.getWest(), bounds.getSouth(), bounds.getEast(), bounds.getNorth()];
            let screenSize = map.getSize();
            let pxDistance = map.distance(map.containerPointToLatLng([10, screenSize.y / 2]), map.containerPointToLatLng([410, screenSize.y / 2]));

            let params = {
              streamid: kqcloud.streamId,
              bbox: currentExtent.toString(),
              gridtype: $("#filter").val(),
              resolution: Math.round((pxDistance / 1000) * 10)
            }
            kqcloud.getStreamAggPoints(params).done(
              function (res) {
                $("#loading").css("display", "none");
                const data = res.cells;
                if (data) {
                  const maxCount = res.maxCount;
                  const minCount = res.minCount;
                  const step = (maxCount - minCount) / 5;// 根据渐变色个数计算请求返回值得区间值

                  for (let key of Object.keys(data)) {
                    let geoJson = Terraformer.WKT.parse(key); // wkt转成geojson格式
                    geoJson.count = data[key];
                    geoJson.max = maxCount;
                    geoJson.min = minCount;
                    geoJson.step = step;

                    if (!aggLayer) {
                      aggLayer = L.geoJson(geoJson, {
                        style: style,
                        onEachFeature: onEachFeature
                      }).addTo(map);
                    } else {
                      aggLayer.addData(geoJson)
                    }
                  }
                }
              });
          }
        }).data("kendoButton");

        var notification = $("#notification").kendoNotification({
          position: {
            pinned: true,
            bottom: 12,
            right: 12
          },
          autoHideAfter: 2000,
          stacking: "up",
          templates: [{
            type: "info",
            template: `<div>#= message #</div>`
          }]
        }).data("kendoNotification");


        L.DomEvent.disableScrollPropagation($("#maptools")[0]).disableClickPropagation($("#maptools")[0]);
      });

    }
  </script>
</body>

</html>
```

