# cesium/example/visualization/themeLayer/heat-map.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/visualization/themeLayer/heat-map.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>热力图</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--引入Cesium.js库相关css样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Widgets/widgets.css"/>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/MapGIS/css/mapgis.css"/>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      // 定义三维视图的主要类
      let map, sceneView, viewer
      let heatMap

      let bounds = {
        east: 114.40295687456313,
        north: 30.467989447011963,
        south: 30.465570241010646,
        west: 114.40024175306026
      }

      function addHeatMap() {
        // 先清除原有的热力图
        removeHeatMap()
        //热力图样式参数
        let options = {
          // 热力半径
          radius: 36,
          // 图层透明度
          alpha: 0.85,
          // 模糊因子
          blur: 0.75,
          // 热力图颜色梯度
          gradient: {
            0.3: 'rgb(0,0,255)',
            0.65: 'rgb(255,255,0)',
            0.8: 'rgb(255,128,0)',
            0.95: 'rgb(255,0,0)'
          },
          //是否自动重算热力半径
          canChange: false
        }
        //创建热力图
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/CesiumHeatmap.html
        heatMap = zondy.cesium.CesiumHeatmap.create(viewer, bounds, options)
        //获取随机点的value数据
        let heatMapData = createHeatMapData()
        // 添加数据集，并设置数据范围
        heatMap.setWGS84Data(30, 150, heatMapData)
      }

      //制造随机点的value数据
      function createHeatMapData() {
        //在矩形框内创建随机点,200个
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/AlgorithmLib.html
        let array = zondy.cesium.AlgorithmLib.getRandomPointByRect(
          bounds.west,
          bounds.south,
          bounds.east,
          bounds.north,
          200
        )
        let heatMapData = []
        for (let i = 0; i < array.length; i++) {
          let element = array[i]
          heatMapData.push({
            x: element.x,
            y: element.y,
            value: randomNum(30, 150)
          })
        }
        return heatMapData
      }

      function randomNum(minNum, maxNum) {
        return parseInt(Math.random() * (maxNum - minNum + 1) + minNum, 10)
      }

      // 清除
      function removeHeatMap() {
        if (heatMap) {
          heatMap.removeLayer()
        }
      }

      //加载中地大楼
      function addZondyBuilding() {
        let url =
          'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D//1.0/ZondyFaceModels/ZondyFaceModels.mcj'
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          url: url,
          // 初始化参数
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DLayer)
      }

      //加载天地图
      function addTDT() {
        let TDTLayer = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/img_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(TDTLayer)
      }

      // 初始化球体
      function initViewer() {
        //初始化图层管理容器
        map = new zondy.Map()
        //初始化地图视图对象
        sceneView = new zondy.cesium.SceneView({
          //视图id
          viewId: 'mapgis-3d-viewer',
          //图层管理容器
          map: map
        })
        //获取视图对象
        viewer = sceneView.getInnerView()
      }

      //初始化
      function init() {
        // 初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 加载天地图
        addTDT()
        //加载中地大楼
        addZondyBuilding()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: auto">
      <div class="sample-button-panel" style="margin-bottom: 0">
        <button type="button" class="layui-btn" onclick="addHeatMap()">
          添加热力图
        </button>
        <button type="button" class="layui-btn" onclick="removeHeatMap()">
          清除
        </button>
      </div>
    </div>
  </body>
</html>
```
