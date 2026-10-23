# cesium/example/layer/modelCacheLayer/point-cloud-model-fileserver.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/modelCacheLayer/point-cloud-model-fileserver.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>点云数据</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let viewer, sceneView, map

      // 添加M3D 2.0缓存图层
      function addM3D20ModelCacheLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/M3DModelCacheLayer.html
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/2.0/zondyM3D_PointCloud/zondy.mcj',
          // 初始化参数
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DLayer)
      }

      // 添加M3D 2.1缓存图层
      function addM3D21ModelCacheLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/M3DModelCacheLayer.html
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/2.1/pointCloud_属性内置_M3D21/pointCloud_属性内置_M3D21.mcj',
          // 初始化参数
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DLayer)
      }

      function loadModel() {
        const selectModel = document.getElementById('select-model').value
        if (selectModel === '1') {
          map.removeAll()
          addM3D20ModelCacheLayer()
        } else if (selectModel === '2') {
          map.removeAll()
          addM3D21ModelCacheLayer()
        }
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

      //构造三维视图类（视图容器div的id，三维视图设置参数）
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
      }

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //加载天地图
        addTDT()
        // 添加M3D 2.0缓存图层
        addM3D20ModelCacheLayer()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 340px">
      <div class="sample-main-panel" style="border: none">
        <label class="layui-form-label">模型类型</label>
        <select
          class="sample-input sample-select"
          id="select-model"
          style="display: inline; width: 200px"
          onchange="loadModel()"
        >
          <option value="1">M3D 2.0 点云模型</option>
          <option value="2">M3D 2.1 点云模型</option>
        </select>
      </div>
    </div>
  </body>
</html>
```
