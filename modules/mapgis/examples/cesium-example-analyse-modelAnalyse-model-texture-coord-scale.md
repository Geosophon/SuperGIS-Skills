# cesium/example/analyse/modelAnalyse/model-texture-coord-scale.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/analyse/modelAnalyse/model-texture-coord-scale.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>纹理缩放</title>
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
      //model的layer
      let tileset = null
      let layerList = []
      let urlM3D2_0 = 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D//1.0/景观示例/景观_建筑模型_1.mcj'
      let urlM3D2_1 = 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/2.1/小别墅_属性内置_M3D21/小别墅_属性内置_M3D21.mcj'
      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //三维视图类构造完毕，添加一个模型
        addModel(urlM3D2_0)
        //添加纹理变形滚动条
        addSlideBar()
        initUI()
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

      function addModel(url) {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/M3DModelCacheLayer.html
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          url: url,
          // 初始化参数
          extensionOptions: {
            autoReset: true
          }
        });
        map.add(M3DLayer);
        M3DLayer.on("layerview-created", function (result) {
          tileset = sceneView.getInnerLayer(result.layer)
          layerList.push(tileset);
        })
      }

      //操作面板添加一个拖动条
      function addSlideBar() {
        //纹理变形触发
        layui.slider.render({
          elem: '#textureCoordScale',
          value: 1,
          min: 0,
          max: 20,
          theme: 'rgb(102, 147, 251)',
          input: true,
          change: function (value) {
            // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium/MapGISM3DSet.html
            tileset.textureCoordScale = new Cesium.Cartesian2(value, value)
          }
        })
      }
      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          let form = layui.form
          //监听选择框
          form.on('select(type)', function (data) {
            while (layerList.length > 0) {
              let layer = layerList.shift()
              viewer.scene.primitives.remove(layer)
            }
            if (data.value === '0') {
              addModel(urlM3D2_0)
            } else {
              addModel(urlM3D2_1)
            }
          })
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label">模型</label>
          <div class="layui-input-block" style="width: 100px">
            <select name="type" lay-verify="required" lay-filter="type">
              <option value="0" selected>景观模型(M3D2.0)</option>
              <option value="1">小别墅(M3D2.1)</option>
            </select>
          </div>
        </div>
      </form>
      <div class="sample-main-panel">
        <div class="slideBarDiv" id="textureCoordScaleDiv">
          纹理变换：
          <div id="textureCoordScale" class="demo-slider"></div>
        </div>
      </div>
    </div>
    <style>
      #textureCoordScale {
        width: 218px;
        display: inline-block;
      }

      .layui-slider {
        top: -2px;
      }
    </style>
  </body>
</html>
```
