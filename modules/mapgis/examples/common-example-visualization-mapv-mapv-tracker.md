# common/example/visualization/mapv/mapv-tracker.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/mapv/mapv-tracker.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>动态轨迹</title>
    <!--引入mapv-->
    <script
      type="text/javascript"
      src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapv/mapv.min.js"
    ></script>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--proj4-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/proj4/proj4.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"
    />
    <!--示例公共样式-->
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"
    />
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类
      let view, map, wmtsLayer

      const {
        WMTSLayer, MapVLayer
      } = zondy.layer
      const { Map, SpatialReference } = zondy
      const { Point } = zondy.geometry

      // 初始化示例
      function init() {
        //初始化图层管理容器
        initView()
        // 添加WMTS底图
        addWMTSLayer()
        // 添加MapV图层
        initMapVData()
      }

      // 初始化MapV数据，并加载图层
      function initMapVData() {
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
          let layer1 = new MapVLayer({
            data: dataSet1,
            mapVOptions: options1
          })

          map.add(layer1)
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

          let layer2 = new MapVLayer({
            data: dataSet2,
            mapVOptions: options2
          })

          map.add(layer2)
        })
      }
      // 添加WMTS图层
      function addWMTSLayer() {
        wmtsLayer = new WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/img_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(wmtsLayer)

        // 图层加载完毕
        wmtsLayer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
          view.goTo({
            center: new Point({
              coordinates: [12720996.73, 3567179.55, 4000000],
              spatialReference: new SpatialReference({
                wkid: 3857
              })
            }),
            zoom: 10
          })
        })
      }

      // 初始化地图视图对象
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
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
    <!--  视图容器div  -->
    <div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
  </body>
</html>
```
