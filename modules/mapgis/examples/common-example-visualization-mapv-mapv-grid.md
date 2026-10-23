# common/example/visualization/mapv/mapv-grid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/mapv/mapv-grid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>方形网格密度</title>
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
        let randomCount = 500
        let data = []
        while (randomCount--) {
          data.push({
            geometry: {
              type: 'Point',
              coordinates: [75 + Math.random() * 50, 20.3 + Math.random() * 20]
            },
            count: 30 * Math.random()
          })
        }

        // 构建对应的dataset
        let dataSet = new mapv.DataSet(data)

        // 设置对应的参数
        let options = {
          fillStyle: 'rgba(55, 50, 250, 0.8)',
          size: 40,
          globalAlpha: 0.5,
          label: {
            show: true,
            fillStyle: 'white',
            shadowColor: 'yellow',
            font: '15px Arial',
            shadowBlur: 10
          },
          gradient: {
            0: 'rgba(49, 54, 149, 0)',
            0.2: 'rgba(69,117,180, 0.7)',
            0.3: 'rgba(116,173,209, 0.7)',
            0.4: 'rgba(171,217,233, 0.7)',
            0.5: 'rgba(224,243,248, 0.7)',
            0.6: 'rgba(254,224,144,0.7)',
            0.7: 'rgba(253,174,97,0.7)',
            0.8: 'rgba(244,109,67,0.8)',
            0.9: 'rgba(215,48,39,0.8)',
            0.95: 'rgba(165, 0, 38,0.8)'
          },
          shadowColor: 'rgba(255, 255, 50, 1)',
          shadowBlur: 10,
          max: 100,
          draw: 'grid'
        }
        let layer = new MapVLayer({
          data: dataSet,
          mapVOptions: options
        })

        map.add(layer)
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
    </script>
  </head>

  <body onload="init();">
    <!--  视图容器div  -->
    <div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
  </body>
</html>
```
