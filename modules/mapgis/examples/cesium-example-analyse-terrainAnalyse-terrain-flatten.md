# cesium/example/analyse/terrainAnalyse/terrain-flatten.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/analyse/terrainAnalyse/terrain-flatten.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>地形压平工具</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/tool.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer
      //绘制工具
      let drawElement = null
      //默认压平到的高度
      let height = 1000
      //绘制的polygon
      let polygon = null
      //绘制的polygon的points
      let positions = null
      //地形压平工具
      let terrainAnalyse = null
      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加影像
        addTDT()
        //三维试图类构造完毕，添加地形
        addTerrain()
        //添加拖动条
        addSlideBar()
      }

      //初始化球体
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
        //开启深度检测
        viewer.scene.globe.depthTestAgainstTerrain = true
        //显示坐标高程显示
        viewer.showPosition()
      }

      function addDrawElement() {
        if (drawElement === null) {
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/DrawElement.html
          drawElement = new zondy.cesium.DrawElement(viewer)
        }
        removeFlatten()
        //利用DrawElement接口，获取一个矩形的东西南北坐标
        drawElement.startDrawingPolygon({
          callback: function (result) {
            //得到绘制矩形接口返回的范围extent，并计算出东南西北点坐标
            positions = result.positions
            //为了演示，增加一个绘制区域
            addDrawPolygon(positions)
            if (terrainAnalyse === null) {
              // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/TerrainAnalyse.html
              terrainAnalyse = new zondy.cesium.TerrainAnalyse(viewer, {})
            }
            terrainAnalyse.terrainFlatten(positions, height)
            //停止绘制，解除鼠标行为
            drawElement.stopDrawing()
          }
        })
      }

      function addDrawPolygon(positions) {
        if (polygon) {
          removeDrawPolygon()
        }
        polygon = new zondy.cesium.DrawElement.PolygonPrimitive({
          positions: positions,
          material: Cesium.Material.fromType('Color', {
            color: new Cesium.Color(249 / 255, 177 / 255, 27 / 255, 0.5)
          })
        })
        viewer.scene.primitives.add(polygon)
      }

      function removeDrawPolygon() {
        if (polygon) {
          viewer.scene.primitives.remove(polygon)
          polygon = null
        }
      }

      function removeFlatten() {
        if (terrainAnalyse) {
          terrainAnalyse.removeTerrainFlatten()
        }
        removeDrawPolygon()
      }

      //操作面板添加一个拖动条
      function addSlideBar() {
        layui.slider.render({
          elem: '#heightSlide',
          value: height,
          max: 4000,
          input: true,
          theme: 'rgb(102, 147, 251)',
          change: function (value) {
            height = value
            if (terrainAnalyse && polygon) {
              terrainAnalyse.terrainFlatten(positions, height)
            }
          }
        })
      }

      //添加天地图影像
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
      //添加地形数据
      function addTerrain() {
        let url =
          'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/TwTerrain/SceneServer'
        let igsSceneLayer = new zondy.layer.IGSSceneLayer({
          url: url,
          // 是否自动定位
          autoReset: false
        })
        map.add(igsSceneLayer)
        // 图层加载完毕
        igsSceneLayer.on('layerview-created', function (result) {
          // 定位到地形
          flyTo()
        })
      }

      // 视点跳转
      function flyTo() {
        //飞到指定视角
        sceneView.flyTo({
          center: [121.0076, 23.3814, 9000.0],
          duration: 2,
          orientation: {
            pitch: Cesium.Math.toRadians(-35.0) //俯仰角
          }
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <div class="sample-main-panel">
        <div class="slideBarDiv">
          压平高度：
          <div id="heightSlide" class="demo-slider"></div>
        </div>
      </div>
      <div class="sample-button-panel">
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="addDrawElement()"
        >
          绘制压平区
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-danger"
          onclick="removeFlatten()"
        >
          移除压平
        </button>
      </div>
    </div>
    <style>
      .slideBarDiv {
        margin: 20px 0;
        color: #fff;
      }

      #heightSlide {
        width: 200px;
        display: inline-block;
      }

      .layui-slider {
        top: -2px;
        width: 101px;
        left: 28px;
      }

      .layui-slider-input {
        width: 75px;
        top: -16px;
        right: -19px;
      }
    </style>
  </body>
</html>
```
