# cesium/example/layer/layerControl/image-layer-elevation-mode-setting.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/layerControl/image-layer-elevation-mode-setting.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>影像图层高程模式设置</title>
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
   <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/analyse.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer, imageryLayer
      let $ = layui.$
      let layerType = 0
      let classificationType = 1

      //添加IGS瓦片图层
      function addTDT() {
        const TDTLayer = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/vec_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(TDTLayer)
        //图层添加完毕事件
        TDTLayer.on('layerview-created', function (result) {
          imageryLayer = sceneView.getInnerLayer(TDTLayer)
          changeClassificationType()
        })
      }

      //加载百度地图
      function addBaiduMap() {
        imageryLayer = viewer.imageryLayers.addImageryProvider(
          new Cesium.BaiduMapImagerProvider({
            ptype: 'tile'
          })
        )
        changeClassificationType()
      }

      // 加载瓦片服务
      function addIGSMapImageLayer() {
        const igsMapImageLayer = new zondy.layer.IGSMapImageLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/MapServer'
        })
        map.add(igsMapImageLayer)
        //图层添加完毕事件
        igsMapImageLayer.on('layerview-created', function (result) {
          imageryLayer = sceneView.getInnerLayer(igsMapImageLayer)
          changeClassificationType()
        })
      }

      //添加M3D服务图层
      function addM3DModelCacheLayer() {
        const M3DModelCacheLayer = new zondy.layer.M3DModelCacheLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/M3Dv2/zondyOSGB/M3dServer',
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DModelCacheLayer)
      }

      // 移除图层数据
      function removeLayer() {
        if (imageryLayer) {
          viewer.scene.imageryLayers.remove(imageryLayer)
          imageryLayer = null
        }
      }

      // 切换加载图层
      function changeLayerByType() {
        $('.layui-form-item-classificationType').show()
        switch (layerType) {
          case 1:
            addTDT()
            break
          case 2:
            addBaiduMap()
            break
          case 3:
            addIGSMapImageLayer()
            break
          case 0:
          default:
            $('.layui-form-item-classificationType').hide()
            break
        }
      }

      // 切换分类模式
      function changeClassificationType() {
        if (!imageryLayer) return
        // 分类：TERRAIN：贴地、CESIUM_3D_TILE：贴模型、BOTH：贴地和模型
        switch (classificationType) {
          case 0:
            imageryLayer.classificationType = Cesium.ClassificationType.TERRAIN
            break
          case 1:
            imageryLayer.classificationType =
              Cesium.ClassificationType.CESIUM_3D_TILE
            break
          case 2:
            imageryLayer.classificationType = Cesium.ClassificationType.BOTH
            break
          default:
            break
        }
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          //切换加载图层
          layui.form.on('select(layerType)', function (data) {
            layerType = parseInt(data.value)
            // 清除图层
            removeLayer()
            changeLayerByType()
          })
          //切换分类模式
          layui.form.on('select(classificationType)', function (data) {
            classificationType = parseInt(data.value)
            changeClassificationType()
          })
        })
        //初始加载
        changeLayerByType()
      }

      //初始化三维球体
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

      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加M3D服务图层
        addM3DModelCacheLayer()
        // 初始化示例UI操作
        initUI()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label">图层数据</label>
          <div class="layui-input-block layui-input-block-select">
            <select id="layerType" name="layerType" lay-filter="layerType">
              <option value="0">无</option>
              <option value="1">天地图</option>
              <option value="2">百度地图</option>
              <option value="3">瓦片服务</option>
            </select>
          </div>
        </div>
        <div
          class="layui-form-item layui-form-item-classificationType"
          style="margin-bottom: 0px"
        >
          <label class="layui-form-label">分类模式</label>
          <div class="layui-input-block layui-input-block-select">
            <select
              id="classificationType"
              name="classificationType"
              lay-filter="classificationType"
            >
              <option value="0">贴地</option>
              <option value="1" selected>贴模型</option>
              <option value="2">贴地和模型</option>
            </select>
          </div>
        </div>
      </form>
    </div>
  </body>
</html>
```
