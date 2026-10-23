# cesium/example/edit/modelEditor/m3d-model-editor.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/edit/modelEditor/m3d-model-editor.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="initial-scale=1,maximum-scale=1,user-scalable=no"
    />
    <title>模型编辑(M3D)</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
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
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/tool.css"
    />
    <script>
      'use strict'
      //定义三维视图的主要类
      let map,
        sceneView,
        viewer,
        IGSSceneLayer,
        M3DModelCacheLayer,
        Cesium3DTilesCacheLayer,
        M3DModelLayer
      //模型编辑工具
      let transformEditor = null

      //添加M3D模型
      function addIGSSceneLayer() {
        IGSSceneLayer = new zondy.layer.IGSSceneLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/高级住所模型/SceneServer',
          // 设置场景初始化参数
          scenes: [
            {
              // 设置子图层初始化参数
              sublayers: [
                {
                  // 子图层id
                  id: '0',
                  // 子图层初始化参数
                  extensionOptions: {
                    // 开启自动跳转
                    autoReset: true
                  }
                }
              ]
            }
          ]
        })
        map.add(IGSSceneLayer)
        // 图层加载完毕
        IGSSceneLayer.on('layerview-created', function (result) {
          let layer = sceneView.getInnerLayer(result.layer, '0')
          initModelTransformTool(layer)
        })
      }

      // 添加M3D缓存图层
      function addM3DModelCacheLayer() {
        M3DModelCacheLayer = new zondy.layer.M3DModelCacheLayer({
          url: 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/2.0/高级住所模型/高级住所模型.mcj',
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DModelCacheLayer)
        // 图层加载完毕
        M3DModelCacheLayer.on('layerview-created', function (result) {
          M3DModelLayer = sceneView.getInnerLayer(result.layer)
          initModelTransformTool(M3DModelLayer)
        })
      }

      // 添加3DTiles缓存模型
      function addCesium3DTilesCacheLayer() {
        Cesium3DTilesCacheLayer = new zondy.layer.Cesium3DTilesCacheLayer({
          url: 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/3DTileset/1.0/dayantaresult/tileset.json'
        })
        map.add(Cesium3DTilesCacheLayer)
        // 图层加载完毕
        Cesium3DTilesCacheLayer.on('layerview-created', function (result) {
          let layer = sceneView.getInnerLayer(result.layer)
          initModelTransformTool(layer)
        })
      }

      // 初始化编辑工具
      function initModelTransformTool(layer) {
        //初始化js编辑工具
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/ModelTransformTool.html
        transformEditor = new zondy.cesium.ModelTransformTool(layer)
        //初始化图形化编辑工具
        transformEditor.initModelEditor(viewer)
      }

      //移动
      function move() {
        transformEditor.activeTranslationEditor()
      }

      function moveTo() {
        transformEditor.setTranslation(
          document.getElementById('longitude').value,
          document.getElementById('latitude').value,
          document.getElementById('height').value
        )
      }

      //旋转
      function rotate() {
        transformEditor.activeRotationEditor()
      }

      function rotateTo() {
        let axis = document.getElementById('axis').value
        transformEditor.setRotation(
          document.getElementById('degree').value,
          axis
        )
      }

      //缩放
      function zoomSingle() {
        transformEditor.activeScaleEditor({
          singleScale: true
        })
      }

      function zoom() {
        transformEditor.activeScaleEditor({
          singleScale: false
        })
      }

      function zoomTo() {
        transformEditor.setScale(
          document.getElementById('xScale').value,
          document.getElementById('yScale').value,
          document.getElementById('zScale').value
        )
      }

      function deactivate() {
        if (transformEditor) {
          transformEditor.deactivate()
        }
      }

      // 恢复模型状态
      function reset() {
        // 销毁工具
        transformEditor.destroy()
        changeModel()
      }

      // 移除图层
      function removeAll() {
        map.removeMany([IGSSceneLayer, Cesium3DTilesCacheLayer])
        map.remove(M3DModelLayer)
      }

      // 切换模型
      function changeModel() {
        // 移除模型
        removeAll()
        let layer = document.getElementById('layer').value
        switch (layer) {
          case 'IGSSceneLayer':
            addIGSSceneLayer()
            break
          case 'M3DModelCacheLayer':
            addM3DModelCacheLayer()
            break
          case 'Cesium3DTilesCacheLayer':
            addCesium3DTilesCacheLayer()
            break
          default:
            break
        }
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
        //添加天地图影像
        addTDT()
        //三维试图类构造完毕，添加一个模型
        addIGSSceneLayer()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 930px">
      <div
        class="sample-main-panel"
        style="border: none; margin-bottom: 0; height: auto"
      >
        <div style="margin-bottom: 12px">
          <span>平移至 - </span>
          <span class="sample-title">经度：</span>
          <input
            class="sample-input"
            type="number"
            id="longitude"
            value="121.1393"
          />
          <span class="sample-title">纬度：</span>
          <input
            class="sample-input"
            type="number"
            id="latitude"
            value="28.8557"
          />
          <span class="sample-title">高度：</span>
          <input class="sample-input" type="number" id="height" value="0" />
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            style="margin-left: 8px"
            onclick="moveTo()"
          >
            开始移动
          </button>
        </div>
        <div style="margin-bottom: 12px">
          <span>旋转模型 - </span>
          <span class="sample-title">旋转角度：</span>
          <input class="sample-input" type="number" id="degree" value="30" />
          <select class="sample-input sample-select" id="axis">
            <option value="Z">绕Z轴</option>
            <option value="X">绕X轴</option>
            <option value="Y">绕Y轴</option>
          </select>
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="rotateTo()"
          >
            开始旋转
          </button>
        </div>
        <div style="margin-bottom: 12px">
          <span>缩放至 - </span>
          <span class="sample-title">X轴：</span>
          <input class="sample-input" type="number" id="xScale" value="2" />
          <span class="sample-title">Y轴：</span>
          <input class="sample-input" type="number" id="yScale" value="2" />
          <span class="sample-title">Z轴：</span>
          <input class="sample-input" type="number" id="zScale" value="2" />
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            style="margin-left: 8px"
            onclick="zoomTo()"
          >
            开始缩放
          </button>
        </div>
        <div style="margin-bottom: 12px">
          <span>激活图形化编辑工具 - </span>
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
            onclick="zoomSingle()"
          >
            缩放(单轴)
          </button>
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="zoom()"
          >
            缩放(三轴)
          </button>
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="deactivate()"
          >
            取消工具激活状态
          </button>
        </div>
        <div>
          <span>加载模型：</span>
          <select
            class="sample-input sample-select"
            id="layer"
            onchange="changeModel()"
          >
            <option value="IGSSceneLayer">IGSSceneLayer</option>
            <option value="M3DModelCacheLayer">M3DModelCacheLayer</option>
            <option value="Cesium3DTilesCacheLayer">
              Cesium3DTilesCacheLayer
            </option>
          </select>
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-danger"
            onclick="reset()"
          >
            恢复模型状态
          </button>
        </div>
      </div>
    </div>
  </body>
</html>
```
