# leaflet/example/visualization/mapV/mapv-tracker.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/leaflet/example/visualization/mapV/mapv-tracker.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>动态轨迹</title>
    <!--引入mapv-->
    <script type="text/javascript" src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapv/mapv.min.js"></script>
    <!--该库集成了leaflet与MapGIS IGServer for JavaScript脚本库-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.css"/>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.js"></script>
    <!--proj4-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/proj4/proj4.js"></script>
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
            center: [30.4937731939636, 114.274651360233],
            zoom: 10
          }
          // 构造Leaflet地图视图对象
          const map = L.map('mapgis-viewer', mapViewOptions)
          // 构造Leaflet瓦片图层的初始化参数
          const layerOptions = initializeOptions(layer)
          // 添加Leaflet瓦片图层到地图视图中
          new zondy.leaflet.layer.WebTileLayer(layer.url, layerOptions).addTo(map)
          // 添加MapV图层
          addMapVLayer(map)
        })

        // 添加MapV图层
        function addMapVLayer(map) {
          httpGetPromise(
            'http://YOUR_MAPGIS_HOST:8200/Vector/txt/tracker/wuhan-car.txt'
          ).then((rs) => {
            let data = []
            let timeData = []
            rs = rs.split('\n')
            let maxLength = 0
            for (let i = 0; i < rs.length; i++) {
              let item = rs[i].split(',')
              let coordinates = []
              if (item.length > maxLength) {
                maxLength = item.length
              }
              for (let j = 0; j < item.length; j += 2) {
                if (item.length === 1) {
                  continue
                }
                coordinates.push(
                  proj4('EPSG:3857', 'EPSG:4326', [item[j], item[j + 1]])
                )
                timeData.push({
                  geometry: {
                    type: 'Point',
                    coordinates: proj4('EPSG:3857', 'EPSG:4326', [
                      item[j],
                      item[j + 1]
                    ])
                  },
                  count: 1,
                  time: j
                })
              }
              data.push({
                geometry: {
                  type: 'LineString',
                  coordinates: coordinates
                }
              })
            }
            // 构建对应的dataset
            let dataSet1 = new mapv.DataSet(data)
            // 设置对应的参数
            // https://github.com/huiyan-fe/mapv/blob/master/API.md
            let options1 = {
              strokeStyle: 'rgba(53,57,255,0.5)',
              coordType: 'bd09mc',
              // globalCompositeOperation: 'lighter',
              shadowColor: 'rgba(53,57,255,0.2)',
              shadowBlur: 3,
              lineWidth: 3.0,
              draw: 'simple'
            }
            // 添加MapV图层
            new zondy.leaflet.layer.MapVLayer(map, dataSet1, options1).addTo(
              map
            );
            // 构建对应的dataset
            let dataSet2 = new mapv.DataSet(timeData)
            // https://github.com/huiyan-fe/mapv/blob/master/API.md
            let options2 = {
              fillStyle: 'rgba(255, 250, 250, 0.2)',
              coordType: 'bd09mc',
              globalCompositeOperation: 'lighter',
              size: 1.5,
              animation: {
                stepsRange: {
                  start: 0,
                  end: 100
                },
                trails: 3,
                duration: 5
              },
              draw: 'simple'
            }
            // 添加MapV图层
            new zondy.leaflet.layer.MapVLayer(map, dataSet2, options2).addTo(
              map
            );
          })
        }
      }

      // 发送请求获取数据
      function httpGetPromise(url) {
        return new Promise(function (resolve, reject) {
          const handler = function () {
            if (this.readyState !== 4) {
              return
            }
            if (this.status === 200) {
              resolve(this.response)
            } else {
              reject(new Error(this.statusText))
            }
          }
          const client = new XMLHttpRequest()
          client.open('GET', url)
          client.onreadystatechange = handler
          client.responseType = 'text'
          client.setRequestHeader('Accept', 'application/json')
          client.send()
        })
      }
    </script>
</head>

<body onload="init();">
<div id="mapgis-viewer" style="position: absolute; display: flex; width: 100%; height: 100%"></div>
</body>
</html>
```
