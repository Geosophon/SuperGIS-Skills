# cesium/example/environmentEffects/particleEffect/flame.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/environmentEffects/particleEffect/flame.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>火焰特效</title>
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
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer
      let stableParticle = null

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加天地图
        addTDT()
        //添加中地大楼模型
        addZondyBuilding()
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
      }

      //添加天地图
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

      //加载中地大楼
      function addZondyBuilding() {
        let url =
          'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D//1.0/ZondyFaceModels/ZondyFaceModels.mcj'
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          url: url,
          extensionOptions: {
            // 开启自动跳转
            autoReset: false
          }
        })
        map.add(M3DLayer)
        // 图层加载完毕
        M3DLayer.on('layerview-created', function (result) {
          flyTo()
        })
      }

      //添加
      function addFlame() {
        removeFlame()
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/StableParticle.html
        stableParticle = new zondy.cesium.StableParticle(
          viewer,
          'http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/image/visual/effects-fire.png',
          [114.40103, 30.4679, 12],
          {
            startColor: new Cesium.Color(1, 1, 1, 1), // 开始的颜色
            endColor: new Cesium.Color(1, 1, 1, 1), // 结束的颜色
            emissionRate: 20.0, // 排放率
            imageSize: new Cesium.Cartesian2(5, 5), // 粒子图像大小
            minimumParticleLife: 6, // 最小粒子周期
            maximumParticleLife: 7, // 最大粒子周期
            minimumSpeed: 9, // 最小速率
            maximumSpeed: 9.5, // 最大速率
            emitter: new Cesium.CircleEmitter(2.0), // 粒子发射器类型
            gravity: 0.5 // 粒子重力
          }
        )
        // 调整视角，便于观看效果
        flyTo()
        // 开始
        stableParticle.start()
      }

      //视点跳转
      function flyTo() {
        //飞到指定视角
        sceneView.flyTo({
          center: [114.401, 30.4703, 370],
          duration: 2,
          orientation: {
            heading: Cesium.Math.toRadians(-180), // 水平偏角，默认正北 0
            pitch: Cesium.Math.toRadians(-45), // 俯视角，默认-90，垂直向下
            roll: 0 // 旋转角
          }
        })
      }

      //移除
      function removeFlame() {
        if (stableParticle) {
          stableParticle.remove()
        }
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: auto">
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-normal"
        onclick="addFlame()"
      >
        添加火焰
      </button>
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-danger"
        onclick="removeFlame()"
      >
        移除火焰
      </button>
    </div>
  </body>
</html>
```
