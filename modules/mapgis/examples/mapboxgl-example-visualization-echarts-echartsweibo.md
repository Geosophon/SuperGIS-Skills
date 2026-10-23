# mapboxgl/example/visualization/echarts/echartsweibo.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/echarts/echartsweibo.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>全国微博签到图</title>
    <!--引入Echarts-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echarts.min.js"></script>
    <!--引入Mapboxgl库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.css"/>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-mapboxgl-plugin.min.js"></script>
    <!--引入jquery-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/jquery/jquery-3.7.1.min.js"></script>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      let view
      const { SpatialReference } = zondy
      const { WebTileLayer, EchartsLayer} = zondy.layer
      const { initializeOptions } = zondy.mapboxgl.util

      // 初始地图视图
      function initViewer() {
        view = new mapboxgl.Map({
          // 容器ID
          container: 'mapgis-viewer',
          // 地图视图坐标系ID
          crs: 'EPSG:3857',
          // 初始化中心点
          center: [112.45, 31.09],
          // 初始化级数
          zoom: 3
        })
      }

      // 添加Echarts图层
      function addEcharts() {
        const grade = [
          '强',
          '中',
          '弱'
        ];
        $.get('http://YOUR_MAPGIS_HOST:8200/Vector/json/weibo/weibo.json', function(weiboData) {
          console.log("weiboData:", weiboData)
          if (typeof weiboData === 'string') {
            weiboData = JSON.parse(weiboData);
          }
          weiboData = weiboData.map(function(serieData, idx) {
            var px = serieData[0] / 1000;
            var py = serieData[1] / 1000;
            var res = [
              [px, py]
            ];

            for (var i = 2; i < serieData.length; i += 2) {
              var dx = serieData[i] / 1000;
              var dy = serieData[i + 1] / 1000;
              var x = px + dx;
              var y = py + dy;
              res.push([x.toFixed(2), y.toFixed(2), 1]);

              px = x;
              py = y;
            }
            return res;
          });
          const options = {
            mapboxgl: {
              roam: true
            },
            coordinateSystem: 'mapboxgl',
            title: {
              text: '中国微博签到图',
              subtext: 'From MapGIS',
              sublink: 'http://www.smaryun.com',
              left: 'center',
              top: 'top',
              textStyle: {
                color: '#fff'
              }
            },
            tooltip: {},
            legend: {
              left: 'right',
              top: 'top',
              data: [grade[0], grade[1], grade[2]],
              textStyle: {
                color: '#ccc'
              }
            },
            series: [{
              name: grade[2],
              type: 'scatter',
              coordinateSystem: 'mapboxgl',
              symbolSize: 1,
              large: true,
              itemStyle: {
                normal: {
                  shadowBlur: 2,
                  shadowColor: 'rgba(37, 140, 249, 0.8)',
                  color: 'rgba(37, 140, 249, 0.8)'
                }
              },
              data: weiboData[0]
            }, {
              name: grade[1],
              type: 'scatter',
              coordinateSystem: 'mapboxgl',
              symbolSize: 1,
              large: true,
              itemStyle: {
                normal: {
                  shadowBlur: 2,
                  shadowColor: 'rgba(14, 241, 242, 0.8)',
                  color: 'rgba(14, 241, 242, 0.8)'
                }
              },
              data: weiboData[1]
            }, {
              name: grade[0],
              type: 'scatter',
              coordinateSystem: 'mapboxgl',
              symbolSize: 1,
              large: true,
              itemStyle: {
                normal: {
                  shadowBlur: 2,
                  shadowColor: 'rgba(255, 255, 255, 0.8)',
                  color: 'rgba(255, 255, 255, 0.8)'
                }
              },
              data: weiboData[2]
            }]
          };
          const echartsLayer = new zondy.layer.EchartsLayer({
            echartsOptions: options
          });
          new zondy.mapboxgl.layer.EchartsLayer(view, echartsLayer.echartsOptions).addTo(view)
        })
      }

      // 添加瓦片图层
      function addLayer() {
        const layer = new WebTileLayer({
          // 加载经纬度的影像地图
          url: "http://t1.tianditu.com/DataServer?T=img_w&x={col}&y={row}&l={level}",
          // 天地图必须加token，且token名为tk
          tokenKey: "tk",
          // token请在天地图官网申请
          tokenValue: "63c5c4f101d68229494bb45d3bf60277",
          // 指定坐标系
          spatialReference: new SpatialReference({ wkid: 3857 })
        })
        // 加载图层元数据
        layer.load().then(() => {
          // 构建mapboxgl引擎需要的样式
          const style = initializeOptions(layer)
          // 添加到mapboxgl地图对象中
          addStyleToMapboxglMap(style)
        })
      }

      // 添加到mapboxgl地图对象中
      function addStyleToMapboxglMap(style) {
        const { sources, layers } = style
        const sourcesArr = Object.entries(sources)
        for (let i = 0; i < sourcesArr.length; i++) {
          const sourceArr = sourcesArr[i]
          view.addSource(sourceArr[0], sourceArr[1])
        }
        for (let j = 0; j < layers.length; j++) {
          view.addLayer(layers[j])
        }
        return true
      }

      // 地图初始化函数
      function init() {
        // 初始地图视图
        initViewer()
        // 添加地图图片图层
        addLayer()
        // 添加Echarts图层
        addEcharts()
      }
    </script>
</head>

<body onload="init()">
<div id="mapgis-viewer"></div>
</body>
</html>
```
