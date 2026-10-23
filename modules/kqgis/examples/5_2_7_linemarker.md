# 5_2_7_linemarker

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`http://YOUR_KQGIS_HOST:18701/kqgis_2d/5_2_7_linemarker.html`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <script>window.lib_path = "../libs/kqwebclient/leaflet/3rd_libs"</script>
    <script type="text/javascript" include="echarts,extramarkers,fontawesome"
            src="../libs/kqwebclient/leaflet/include-leaflet.js"></script>
    <script src="../js/demo_setting.js"></script>
    <script type="text/javascript" src="../libs/kqwebclient/leaflet/kq-release.js"></script>
    <link rel="stylesheet" href="../css/demo.css"/>
</head>
<body onload="onload()">

<div id="map"></div>

<script type="text/javascript">
  function onload() {

    // 初始化地图
    var map = L.map('map', {
      center: [35.0, 108],
      zoom: 5,
      zoomControl: false,
    });

    // 添加智图 矢量图层 午夜蓝
    L.kqmap.mapping.geoqTileLayer({
      layerType: "ChinaOnlineStreetPurplishBlue",
    }).addTo(map);

    var option = {
      title: {
        subtext: "纯属虚构"
      },
      tooltip: {
        trigger: 'axis'
      },
      legend: {
        data: ["最高气温", "最低气温"]
      },
      toolbox: {
        show: true,
        feature: {
          dataZoom: {
            yAxisIndex: 'none'
          },
          magicType: {type: ['line', 'bar']},
          restore: {},
          saveAsImage: {}
        }
      },
      xAxis: {
        type: 'category',
        boundaryGap: false,
        data: ["周一", "周二", "周三", "周四", "周五", "周六", "周日"]
      },
      yAxis: {
        type: 'value',
        axisLabel: {
          formatter: '{value} °C'
        }
      },
      series: [
        {
          name: "最高气温",
          type: 'line',
          data: [11, 11, 15, 13, 12, 13, 10],
          markPoint: {
            data: [
              {type: 'max', name: "最大值"},
              {type: 'min', name: "Z值范围 最小值:"}
            ]
          },
          markLine: {
            data: [
              {type: 'average', name: "平均值"},
              [{
                symbol: 'none',
                x: '90%',
                yAxis: 'max'
              }, {
                symbol: 'circle',
                label: {
                  normal: {
                    position: 'start',
                    formatter: "最大值："
                  }
                },
                type: 'max',
                name: "最高点"
              }]
            ]
          }
        },
        {
          name: "最低气温",
          type: 'line',
          data: [1, -2, 2, 5, 3, 2, 0],
          markPoint: {
            data: [
              {type: 'max', name: "最大值："},
              {type: 'min', name: "Z值范围 最小值:"}
            ]
          },
          markLine: {
            data: [
              {type: 'average', name: "平均值"},
              [{
                symbol: 'none',
                x: '90%',
                yAxis: 'min'
              }, {
                symbol: 'circle',
                label: {
                  normal: {
                    position: 'start',
                    formatter: "Z值范围 最小值:"
                  }
                },
                type: 'min',
                name: "最低点"
              }]
            ]
          }
        }
      ]
    };
    var div = L.DomUtil.create('div');
    var chart = echarts.init(div, '', {
      width: 600,
      height: 400
    });
    chart.setOption(option);
    query();

    var resultLayer = null;

    function query() {
      $.get('../data/temperature.json', function (recordsets) {
        recordsets.map(function (record) {
          console.log("record.features.features " + JSON.stringify(record.features.features.length));

          resultLayer = L.geoJSON(record.features, {
            coordsToLatLng: function (coords) {
              var latlng = L.CRS.EPSG3857.unproject(L.point(coords[0], coords[1]));
              latlng.alt = coords[2];
              return latlng;
            },

            pointToLayer: function(feature, latlng) {
              var redMarker = L.ExtraMarkers.icon({
                icon: 'fa-thermometer-full',
                markerColor: "blue",
                shape: 'penta',
                prefix: 'fa',
              });

              return L.marker(latlng, {icon: redMarker});
            }
          }).bindPopup(function (layer) {
            var city = layer.feature.properties.NAME;
            chart.setOption({
              title: {
                text: city + "未来一周气温变化",
              },
              series: [
                {
                  name: "最高气温",
                  data: [10 + Math.ceil(Math.random() * 10), 10 + Math.ceil(Math.random() * 10), 10 + Math.ceil(Math.random() * 10), 10 + Math.ceil(Math.random() * 10), 10 + Math.ceil(Math.random() * 10), 10 + Math.ceil(Math.random() * 10), 10 + Math.ceil(Math.random() * 10)],
                },
                {
                  name: "最低气温",
                  data: [8 - Math.ceil(Math.random() * 10), 8 - Math.ceil(Math.random() * 10), 8 - Math.ceil(Math.random() * 10), 8 - Math.ceil(Math.random() * 10), 8 - Math.ceil(Math.random() * 10), 8 - Math.ceil(Math.random() * 10), 8 - Math.ceil(Math.random() * 10)],

                }
              ]
            });
            return chart.getDom();
          }, {maxWidth: 700}).addTo(map);
        })
      })
    }

  }
</script>
</body>
</html>
```

