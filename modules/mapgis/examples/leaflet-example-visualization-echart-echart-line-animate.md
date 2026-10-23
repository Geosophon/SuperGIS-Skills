# leaflet/example/visualization/echart/echart-line-animate.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/leaflet/example/visualization/echart/echart-line-animate.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>路径图-公交路线</title>
    <!--引入echarts-->
    <script type="text/javascript" src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echarts.min.js"></script>
    <!-- jquery -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/jquery/jquery-3.7.1.min.js"></script>
    <!--该库集成了leaflet与MapGIS IGServer for JavaScript脚本库-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.css"/>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.js"></script>
    <!--plugin库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-leaflet-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <!--css-->
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      const { WebTileLayer } = zondy.layer
      const { initializeCRS, initializeOptions } = zondy.leaflet.util
      // 初始化示例
      function init() {
        // 添加图层
        addLayer()
      }

      // 添加图层
      function addLayer() {
        // 构造一个网路瓦片图层对象
        const layer = new WebTileLayer({
          // 服务基地址
          url: 'http://t1.tianditu.com/DataServer?T=img_c&x={x}&y={y}&l={z}',
          // token名
          tokenKey: 'tk',
          // token值
          tokenValue: getTDTToken()
        })
        // 加载元数据
        layer.load().then(function () {
          // 构造Leaflet地图视图的初始化参数
          const crs = initializeCRS(layer)
          const mapViewOptions = {
            crs: crs,
            center: [40.027313232421875, 116.2847900390625],
            zoom: 9
          }
          // 构造Leaflet地图视图对象
          const map = L.map('mapgis-viewer', mapViewOptions)
          // 构造Leaflet瓦片图层的初始化参数
          const layerOptions = initializeOptions(layer)
          // 添加Leaflet瓦片图层到地图视图中
          new zondy.leaflet.layer.WebTileLayer(layer.url, layerOptions).addTo(map)
          // 添加Echarts图层
          addEchartsLayer(map)
        })

        // 添加echarts图层
        function addEchartsLayer(map) {
          $.get(
            'http://YOUR_MAPGIS_HOST:8200/Vector/json/line/line-bus.json',
            function (data) {
              let hStep = 300 / (data.length - 1)
              const busLines = [].concat.apply(
                [],
                data.map(function (busLine, idx) {
                  let prevPt
                  let points = []
                  for (let i = 0; i < busLine.length; i += 2) {
                    let pt = [busLine[i], busLine[i + 1]]
                    if (i > 0) {
                      pt = [prevPt[0] + pt[0], prevPt[1] + pt[1]]
                    }
                    prevPt = pt

                    points.push([pt[0] / 1e4, pt[1] / 1e4])
                  }
                  return {
                    coords: points,
                    lineStyle: {
                      normal: {
                        color: echarts.color.modifyHSL(
                          '#5A94DF',
                          Math.round(hStep * idx)
                        )
                      }
                    }
                  }
                })
              )
              let option = {
                series: [
                  {
                    type: 'lines',
                    coordinateSystem: 'leaflet',
                    polyline: true,
                    data: busLines,
                    silent: true,
                    lineStyle: {
                      normal: {
                        // color: '#c23531',
                        // color: 'rgb(200, 35, 45)',
                        opacity: 0.2,
                        width: 1
                      }
                    },
                    progressiveThreshold: 500,
                    progressive: 200
                  },
                  {
                    type: 'lines',
                    coordinateSystem: 'leaflet',
                    polyline: true,
                    data: busLines,
                    lineStyle: {
                      normal: {
                        width: 0
                      }
                    },
                    effect: {
                      constantSpeed: 20,
                      show: true,
                      trailLength: 0.1,
                      symbolSize: 1.5
                    },
                    zlevel: 1
                  }
                ]
              }
              // 添加leaflet的echarts图层
              new zondy.leaflet.layer.EchartsLayer(map, option).addTo(map)
            }
          )
        }
      }
    </script>
</head>

<body onload="init();">
<div
        id="mapgis-viewer"
        style="position: absolute; display: flex; width: 100%; height: 100%"
></div>
</body>
</html>
```
