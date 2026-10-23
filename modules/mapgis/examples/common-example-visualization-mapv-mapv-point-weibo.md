# common/example/visualization/mapv/mapv-point-weibo.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/mapv/mapv-point-weibo.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>点微博数据</title>
    <!--引入mapv-->
    <script
      type="text/javascript"
      src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapv/mapv.min.js"
    ></script>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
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
          'http://YOUR_MAPGIS_HOST:8200/Vector/json/pointWeibo/weibo.json'
        ).then((rs) => {
          let data1 = []
          let data2 = []
          let data3 = []
          for (let i = 0; i < rs[0].length; i++) {
            let geoCoord = rs[0][i].geoCoord
            data1.push({
              geometry: {
                type: 'Point',
                coordinates: geoCoord
              }
            })
          }

          for (let i = 0; i < rs[1].length; i++) {
            let geoCoord = rs[1][i].geoCoord
            data2.push({
              geometry: {
                type: 'Point',
                coordinates: geoCoord
              },
              time: Math.random() * 10
            })
          }

          for (let i = 0; i < rs[2].length; i++) {
            let geoCoord = rs[2][i].geoCoord
            data3.push({
              geometry: {
                type: 'Point',
                coordinates: geoCoord
              }
            })
          }
          // 构建对应的dataset
          let dataSet1 = new mapv.DataSet(data1)
          // 设置对应的参数
          // https://github.com/huiyan-fe/mapv/blob/master/API.md
          let options1 = {
            fillStyle: 'rgba(200, 200, 0, 0.8)',
            bigData: 'Point',
            size: 0.7,
            draw: 'simple'
          }
          let layer = new MapVLayer({
            data: dataSet1,
            mapVOptions: options1
          })

          map.add(layer)

          let dataSet2 = new mapv.DataSet(data2)
          let options2 = {
            fillStyle: 'rgba(255, 250, 0, 0.8)',
            size: 0.7,
            bigData: 'Point',
            draw: 'simple'
          }
          let layer2 = new MapVLayer({
            data: dataSet2,
            mapVOptions: options2
          })

          map.add(layer2)

          let dataSet3 = new mapv.DataSet(data3)
          let options3 = {
            fillStyle: 'rgba(255, 250, 250, 0.6)',
            size: 0.7,
            bigData: 'Point',
            draw: 'simple'
          }
          let layer3 = new MapVLayer({
            data: dataSet3,
            mapVOptions: options3
          })

          map.add(layer3)

          let dataSet4 = new mapv.DataSet(data2)
          let options4 = {
            fillStyle: 'rgba(255, 250, 250, 0.9)',
            size: 1.1,
            draw: 'simple',
            bigData: 'Point',
            animation: {
              stepsRange: {
                start: 0,
                end: 10
              },
              trails: 1,
              duration: 6
            }
          }
          let layer4 = new MapVLayer({
            data: dataSet4,
            mapVOptions: options4
          })

          map.add(layer4)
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
              coordinates: [12520996.73, 3637179.55, 4000000],
              spatialReference: new SpatialReference({
                wkid: 3857
              })
            }),
            zoom: 5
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
          client.responseType = 'json'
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
