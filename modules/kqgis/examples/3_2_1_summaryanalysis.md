# 3_2_1_summaryanalysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/3_2_1_summaryanalysis.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="leaflet.easybutton,fontawesome,turf,echarts"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.common.min.css"/>
    <link rel="stylesheet" href="../libs/kendoui/styles/web/kendo.materialblack.min.css"/>
    <script src="../libs/kendoui/js/kendo.ui.core.min.js"></script>
    <script src="../js/formatJson.js"></script>
    <script src="../js/tools.js"></script>
    <style>
        .summary_analysis {
            padding: 6px 8px;
            font: 14px/16px Arial, Helvetica, sans-serif;
            color: white;
            opacity: 0.8;
            background-color: #0C0C0C;
            box-shadow: 2px 2px 2px #888888;
            border-radius: 5px;
            width: 300px;
            height: 470px;
        }
        #maptools {
            display: flex;
            flex-direction: column;
        }
        #maptools div:nth-of-type(1),
        #maptools div:nth-of-type(2),
        #maptools div:nth-of-type(3),
        #maptools div:nth-of-type(4) {
            height: 70px;
            width: 300px;
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            align-items: center;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(1),
        #maptools div:nth-of-type(2) > span:nth-of-type(1),
        #maptools div:nth-of-type(3) > span:nth-of-type(1),
        #maptools div:nth-of-type(4) > span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
        }
        #maptools div:nth-of-type(1) > span:nth-of-type(2),
        #maptools div:nth-of-type(2) > span:nth-of-type(2),
        #maptools div:nth-of-type(3) > span:nth-of-type(2),
        #maptools div:nth-of-type(4) > span:nth-of-type(2) {
            width: 100%;
        }
        #maptools div:nth-of-type(5) {
            height: 150px;
            width: 300px;
            display: flex;
            flex-direction: column;
            justify-content: space-around;
            align-items: center;
        }
        #maptools div:nth-of-type(5) > span:nth-of-type(1) {
            width: 100%;
            padding: 10px;
        }
        #result {
            width: 100%;
            height: 150px;
        }
        #result::-webkit-scrollbar {
            width: 5px;
        }
        #result::-webkit-scrollbar-track {
            display: none;
        }
        #result::-webkit-scrollbar-thumb {
            background-color: grey;
            border-radius: 2px;
        }
        #query {
            margin: 10px 0;
        }
        .k-notification-info {
            background-color: rgba(0, 0, 0, 0.5);
            border: none;
            padding: 8px 12px;
        }
    </style>
</head>
<body onload="onload()">

<div id="map"></div>
<div id="notification"></div>

<script type="text/javascript">
  function onload() {
    // 设置resolutions
    var resolutions = [];

    for (var i = 0; i < 19; i++) {
      resolutions.push(0.703125 * 2 / (Math.pow(2, i)));
    }

    // 初始化地图
    var map = L.map('map', {
      center: [39.7633601089751, 116.431666003349],
      zoom: 8,
      zoomControl: false,
      crs: new L.Proj.CRS("EPSG:4326",
        {
          origin: [-180.000000, 90.000000],
          resolutions: resolutions,
          bounds: L.bounds([-180.000000, -90.000000], [180.000000, 90.000000])
        })
    });

    // 添加wms图层
    var url = service_ip + "/KQGis/rest/services/jingjin4326/MapServer/export";
    L.kqmap.mapping.singleKanqLayer(url, {
      layers: [1],
      style: "default",
      format: "image/png",
      transparent: true
    }).addTo(map);

    L.Control.SummaryAnalysis = L.Control.extend({
      onAdd: function (map) {
        var control_html =  L.DomUtil.create('div', 'summary_analysis');
        var template = `<div id="maptools">
                            <div>
                                  <span>图层ID</span>
                                <input id="layer" type="text">
                            </div>
                            <div>
                                <span>分组字段</span>
                                <input id="group_field" type="text">
                            </div>
                            <div>
                                <span>汇总字段</span>
                                <input id="summary_field" type="text">
                            </div>
                            <div>
                                <span>汇总类型</span>
                                <input id="summary_type" type="text">
                            </div>
                            <div>
                                <span>分析结果</span>
                                <textarea id="result" class="k-textbox" style="resize: none"></textarea>
                            </div>
                            <button id="query">汇总分析</button>
                        </div>
                        `;
        setTimeout(function () {
          $(".summary_analysis").append(template);
        });

        return control_html;
      },

    });
    L.control.summaryAnalysis = function(opts) {
      return new L.Control.SummaryAnalysis(opts);
    };
    L.control.summaryAnalysis({ position: 'topleft' }).addTo(map);

    var geometry = {"type":"FeatureCollection","features":[{"type":"Feature","properties":{"options":{"stroke":true,"color":"#3388ff","weight":4,"opacity":0.5,"fill":true,"fillColor":null,"fillOpacity":0.2,"showArea":true,"clickable":true,"_dashArray":null}},"geometry":{"type":"Polygon","coordinates":[[[115.17110658,38.41897237],[115.17110658,41.72778777],[118.56969331,41.72778777],[118.56969331,38.41897237],[115.17110658,38.41897237]]]}}],"proj4":"+proj=longlat +datum=WGS84 +no_defs","prj":"GEOGCS[\"GCS_WGS_1984\",DATUM[\"D_WGS_1984\",SPHEROID[\"WGS_1984\",6378137.0,298.257223563]],PRIMEM[\"Greenwich\",0.0],UNIT[\"Degree\",0.0174532925199433],AUTHORITY[\"EPSG\",4326]]"};
    var polygon = L.geoJson(geometry, {
      style: {
        "color": "blue",
        "weight": 1
      }
    }).addTo(map);
    map.flyToBounds(polygon.getBounds());

    setTimeout(function () {
      // 初始化kendo容器
      $("#layer").kendoDropDownList({
        dataSource: [
          {text:'Line图层', value: 3},
          {text:'Polygon图层', value: 4},
        ],
        dataTextField: "text",
        dataValueField: "value",
        index: 1,
        change: layerOnChange
      }).data('kendoDropDownList');
      var groupField =  $("#group_field").kendoDropDownList({
        dataSource: ['LANDTYPE'],
        change: groupFieldOnChange
      }).data("kendoDropDownList");
      var summaryField = $("#summary_field").kendoDropDownList({
        dataSource: [
          {text: '面积', value: '$area$'},
          {text: '长度', value: '$length$'},
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: summaryFieldOnChange
      }).data("kendoDropDownList");
      var summaryType =  $("#summary_type").kendoDropDownList({
        dataSource: [
          {text: '求和', value: 'sum'},
          {text: '最小值', value: 'min'},
          {text: '最大值', value: 'max'},
          {text: '平均值', value: 'avg'},
          {text: '计数', value: 'count'},
        ],
        dataTextField: "text",
        dataValueField: "value",
        change: summaryTypeOnChange
      }).data("kendoDropDownList");
      $("#query").kendoButton().data("kendoButton");
      var notification  = $("#notification").kendoNotification({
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

      // 接口options
      var options = {};
      options.url = service_ip + "/KQGis/rest/services/jingjin4326";
      options.reqCount = 200;
      options.layerId = $("#layer").val();
      options.geometry = JSON.stringify(getGeomFromFeatureCollection(geometry));
      options.where = '';
      options.geoSRS = 'EPSG:4326';
      options.areaSRS = 'EPSG:4326';
      options.groupfields = $("#group_field").val();
      options.summaryfields = $("#summary_field").val();
      options.summarytypes = $("#summary_type").val();
      options.isOverlap = true;

      function layerOnChange() {
        options.layerId = $("#layer").val();
        if (options.layerId === "3") {
          groupField.setDataSource(['LATITUDE']);
          groupField.select(0);
          summaryField.setDataSource([
            {text: '长度', value: '$length$'}
          ]);
          summaryField.select(0);
          options.groupfields = $("#group_field").val();
          options.summaryfields = $("#summary_field").val();
        }
        else if (options.layerId === "4") {
          groupField.setDataSource(['LANDTYPE']);
          groupField.select(0);
          summaryField.setDataSource([
            {text: '面积', value: '$area$'},
            {text: '长度', value: '$length$'},
          ]);
          summaryField.select(0);
          options.groupfields = $("#group_field").val();
          options.summaryfields = $("#summary_field").val();
        }
      }

      function groupFieldOnChange() {
        options.groupfields = $("#group_field").val();
      }

      function summaryFieldOnChange() {
        options.summaryfields = $("#summary_field").val();
      }

      function summaryTypeOnChange() {
        options.summarytypes = $("#summary_type").val();
      }

      $("#query").on("click", function () {
        var query = new L.kqmap.services.SummaryAnalysis(options);
        query.queryAsync(onsuccess, onfailed);
      });

      var echartsLayer = [];
      var onsuccess = function (response) {
        map.removeLayer(echartsLayer);

        $("#result").val(formatJson(JSON.parse(response).result));

        map.flyToBounds(polygon.getBounds());

        var legendData = [];
        var seriesData = [];
        if (options.summarytypes === "sum") {
          for (var i = 0; i < JSON.parse(response).result.items.length; i++) {
            var name = JSON.parse(response).result.items[i].name ? JSON.parse(response).result.items[i].name : '其他'
            legendData.push(name);
            seriesData.push({
              name: name,
              value: JSON.parse(response).result.items[i].values[0].sum
            });
          }
        } else if (options.summarytypes === "min") {
          for (var i = 0; i < JSON.parse(response).result.items.length; i++) {
            var name = JSON.parse(response).result.items[i].name ? JSON.parse(response).result.items[i].name : '其他'
            legendData.push(name);
            seriesData.push({
              name: name,
              value: JSON.parse(response).result.items[i].values[0].min
            });
          }
        } else if (options.summarytypes === "max") {
          for (var i = 0; i < JSON.parse(response).result.items.length; i++) {
            var name = JSON.parse(response).result.items[i].name ? JSON.parse(response).result.items[i].name : '其他'
            legendData.push(name);
            seriesData.push({
              name: name,
              value: JSON.parse(response).result.items[i].values[0].max
            });
          }
        } else if (options.summarytypes === "avg") {
          for (var i = 0; i < JSON.parse(response).result.items.length; i++) {
            var name = JSON.parse(response).result.items[i].name ? JSON.parse(response).result.items[i].name : '其他'
            legendData.push(name);
            seriesData.push({
              name: name,
              value: JSON.parse(response).result.items[i].values[0].avg
            });
          }
        } else if (options.summarytypes === "count") {
          for (var i = 0; i < JSON.parse(response).result.items.length; i++) {
            var name = JSON.parse(response).result.items[i].name ? JSON.parse(response).result.items[i].name : '其他'
            legendData.push(name);
            seriesData.push({
              name: name,
              value: JSON.parse(response).result.items[i].count
            });
          }
        }
        var option = {
          title: {
            text: '汇总分析',
            subtext: options.summarytypes,
            x: 'right'
          },
          tooltip: {
            trigger: 'item',
            formatter: "{a} <br/>{b} : {c} ({d}%)"
          },
          legend: {
            type: 'scroll',
            orient: 'vertical',
            right: 10,
            bottom: 30,
            data: legendData,
          },
          series: [
            {
              name: '地区',
              type: 'pie',
              radius: '20%',
              center: ['90%', '30%'],
              data: seriesData,
              itemStyle: {
                emphasis: {
                  shadowBlur: 10,
                  shadowOffsetX: 0,
                  shadowColor: 'rgba(0, 0, 0, 0.8)'
                }
              }
            }
          ]
        };

        echartsLayer = L.kqmap.overlay.echartsLayer(option).addTo(map);

        notification.show({
          message: "请求成功"
        }, "info");
      };

      var onfailed = function () {
        notification.show({
          message: "请求失败"
        }, "info");
      }
    });

  }
</script>
</body>
</html>
```

