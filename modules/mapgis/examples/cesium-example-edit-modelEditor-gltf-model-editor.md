# cesium/example/edit/modelEditor/gltf-model-editor.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/edit/modelEditor/gltf-model-editor.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>模型编辑(GLTF)</title>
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
      //模型
      let model = null
      //模型编辑工具
      let transformEditor = null

      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加天地图影像
        addTDT()
        //三维试图类构造完毕，添加一个模型
        addModel()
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

      //移动
      function move() {
        transformEditor = createTransformEditor()
        //先关闭激活
        let viewModel = transformEditor.viewModel
        viewModel.deactivate()
        viewModel.setModeTranslation()
        viewModel.activate()
      }

      //旋转
      function rotate() {
        transformEditor = createTransformEditor()
        //先关闭激活
        let viewModel = transformEditor.viewModel
        viewModel.deactivate()
        viewModel.setModeRotation()
        viewModel.activate()
      }

      //缩放
      function zoom() {
        transformEditor = createTransformEditor()
        //先关闭激活
        let viewModel = transformEditor.viewModel
        viewModel.deactivate()
        viewModel.setModeScale()
        viewModel.activate()
      }

      //鼠标右键，取消编辑工具的激活状态
      function deactivate() {
        if (transformEditor) {
          if (transformEditor.viewModel) {
            transformEditor.viewModel.deactivate()
          }
        }
      }

      //模型编辑工具
      function createTransformEditor() {
        if (transformEditor === null) {
          //创建编辑器
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/ModelEditor.html
          transformEditor = new zondy.cesium.ModelEditor({
            container: viewer.container,
            scene: viewer.scene,
            transform: model.modelMatrix,
            boundingSphere: model.boundingSphere
            // originOffset: new Cesium.Cartesian3(5,5,5)
          })
        }
        return transformEditor
      }

      function addTDT() {
        let TDTLayer = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/vec_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(TDTLayer)
      }

      function addModel() {
        let glbUrl =
          'http://YOUR_MAPGIS_HOST:8200/3DData/Model/glb/CesiumMilkTruck.glb'
        let position = Cesium.Cartesian3.fromDegrees(118.0385, 42.6374, 0)
        let modelMatrix = Cesium.Transforms.headingPitchRollToFixedFrame(
          position,
          new Cesium.HeadingPitchRoll()
        )
        let modelObj = {
          id: 'modelPrimitive',
          url: glbUrl,
          modelMatrix: modelMatrix,
          scale: 100.0
        }
        if (Cesium.Model.fromGltfAsync) {
          Cesium.Model.fromGltfAsync(modelObj).then(res => {
            model = res
            viewer.scene.primitives.add(model)
            //飞到指定视角
            sceneView.goTo({
              center: [118.0385, 42.6374, 5000]
            })
          })
        } else if (Cesium.Model.fromGltf) {
          model = Cesium.Model.fromGltf(modelObj)
          viewer.scene.primitives.add(model)
          //飞到指定视角
          sceneView.goTo({
            center: [118.0385, 42.6374, 5000]
          })
        }
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 324px">
      <div class="sample-button-panel" style="margin-top: 0">
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="move()"
        >
          移动
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="rotate()"
        >
          旋转
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="zoom()"
        >
          缩放
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-danger"
          onclick="deactivate()"
        >
          取消工具激活状态
        </button>
      </div>
    </div>
  </body>
</html>
```
