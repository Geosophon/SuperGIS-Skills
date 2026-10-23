# cesium/example/visualization/MapV/mapv-migrate.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/visualization/MapV/mapv-migrate.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>迁移图</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--引入mapv-->
        <script type="text/javascript" src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapv/mapv.min.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      // 定义三维视图的主要类
      let viewer = null
      let sceneViewer = null
      let map = null
      //mapv参数相关数据
      let data = []
      let timeData = []

      function initMapVData() {
        // 构造数据
        httpGetPromise(
          'http://YOUR_MAPGIS_HOST:8200/Vector/csv/migrate/qianxi-time.csv'
        ).then((rs) => {
          let items = rs.split('|')
          for (let i = 0; i < items.length; i++) {
            let itemArr = items[i].split(/\n/)
            for (let k = 0; k < itemArr.length; k++) {
              if (!!itemArr[k]) {
                let item = itemArr[k].split(/\t/)
                if (item[0] === '起点城市' || item[0] === '迁出城市') {
                  var cityBegin = item[1]
                }
                if (
                  item[0] !== '起点城市' ||
                  (item[0] !== '迁出城市' && item.length > 1)
                ) {
                  let cityCenter1 = mapv.utilCityCenter.getCenterByCityName(
                    item[0].replace(/市|省/, '')
                  )
                  let cityCenter2 = mapv.utilCityCenter.getCenterByCityName(
                    cityBegin.replace(/市|省/, '').trim()
                  )
                  if (cityCenter1) {
                    if (Math.random() > 0.7) {
                      curive(cityCenter2, cityCenter1, 50)
                    }
                    data.push({
                      geometry: {
                        type: 'LineString',
                        coordinates: [
                          [cityCenter1.lng, cityCenter1.lat],
                          [cityCenter2.lng, cityCenter2.lat]
                        ]
                      },
                      count: 100 * Math.random()
                    })
                  }
                }
              }
            }
          }
          // 构建对应的dataset
          let dataSet1 = new mapv.DataSet(data)
          // 设置对应的参数
          // https://github.com/huiyan-fe/mapv/blob/master/API.md
          let options1 = {
            context: '2d', //cesium必须设置画布为2d
            cesium: {
              postRender: true,
              postRenderFrame: 0
            },
            strokeStyle: 'rgba(55, 50, 250, 0.3)',
            globalCompositeOperation: 'lighter',
            shadowColor: 'rgba(55, 50, 250, 0.5)',
            methods: {
              click: function (item) {}
            },
            gradient: {
              0: 'rgba(55, 50, 250, 0)',
              1: 'rgba(55, 50, 250, 1)'
            },
            lineWidth: 0.2,
            draw: 'intensity' // 绘制强度图
          }

          // 声明cesium的mapv图层并将其显示到三维球上
          let lineLayer = new zondy.layer.MapVLayer({
            data: dataSet1,
            mapVOptions: options1
          })

          map.add(lineLayer)
          // 构建对应的dataset
          let dataSet2 = new mapv.DataSet(timeData)
          let options2 = {
            context: '2d', //cesium必须设置画布为2d
            fillStyle: 'rgba(255, 250, 250, 0.9)',
            size: 0.5,
            animation: {
              type: 'time',
              stepsRange: {
                start: 0,
                end: 50
              },
              trails: 1,
              duration: 5
            },
            draw: 'simple' // 绘制简单图
          }
          // 声明cesium的mapv图层并将其显示到三维球上
          let mapLayer = new zondy.layer.MapVLayer({
            data: dataSet2,
            mapVOptions: options2
          })

          map.add(mapLayer)
        })
      }

      function curive(fromPoint, endPoint, n) {
        var delLng = (endPoint.lng - fromPoint.lng) / n
        var delLat = (endPoint.lat - fromPoint.lat) / n

        for (var i = 0; i < n; i++) {
          var pointNLng = fromPoint.lng + delLng * i
          var pointNLat = fromPoint.lat + delLat * i
          timeData.push({
            geometry: {
              type: 'Point',
              coordinates: [pointNLng, pointNLat]
            },
            count: 1,
            time: i
          })
        }
      }

      function init() {
        //初始化图层管理容器
        map = new zondy.Map()
        //初始化地图视图对象
        sceneViewer = new zondy.cesium.SceneView({
          //视图id
          viewId: 'mapgis-3d-viewer',
          //图层管理容器
          map: map
        })
        //创建切换Cesium版本的按钮
        createChangeTab()
        viewer = sceneViewer.getInnerView()
        // 添加天地图
        const tdtUrl = 'https://t{s}.tianditu.gov.cn/';
        // 服务负载子域
        const subdomains=['0','1','2','3','4','5','6','7'];
        // 叠加影像服务
        const tdtProvider = new zondy.cesium.UrlTemplateImageryProvider({
            url: tdtUrl + 'DataServer?T=img_w&x={x}&y={y}&l={z}&tk=' + getTDTToken(),
            subdomains: subdomains,
            tilingScheme : new Cesium.WebMercatorTilingScheme(),
            maximumLevel : 18
        });
        viewer.imageryLayers.addImageryProvider(tdtProvider)
        initMapVData()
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
          client.responseType = 'text/csv'
          client.setRequestHeader('Accept', 'application/json')
          client.send()
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
  </body>
</html>
```
