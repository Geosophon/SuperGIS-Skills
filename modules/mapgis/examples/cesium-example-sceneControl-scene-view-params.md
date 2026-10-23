# cesium/example/sceneControl/scene/view-params.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/scene/view-params.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>视图参数</title>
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
      let $ = layui.jquery
      let minZoom = 15,
        maxZoom = 20

      // 自动获取视图参数
      function getViewParams() {
        // scale
        $('.scale-value').text(parseInt(sceneView.scale))

        // zoom
        $('#zoom-input').val(sceneView.zoom)
        $('#min-zoom-input').val(sceneView.minZoom)
        $('#max-zoom-input').val(sceneView.maxZoom)

        // center
        let center = sceneView.center
        $('#center-lon-input').val(center.coordinates[0])
        $('#center-lat-input').val(center.coordinates[1])

        // extent
        let extent = sceneView.getExtent()
        $('#extent-xmin-input').val(`xmin:${extent.xmin}`)
        $('#extent-xmax-input').val(`xmax:${extent.xmax}`)
        $('#extent-ymin-input').val(`ymin:${extent.ymin}`)
        $('#extent-ymax-input').val(`ymax:${extent.ymax}`)
      }

      //视角跳转
      function flyTo(lon, lat) {
        //飞到指定视角
        sceneView.flyTo({
          center: [lon, lat, 354],
          orientation: {
            pitch: Cesium.Math.toRadians(-28.65) //俯仰角
          }
        })
      }

      // 移除sceneView
      function destroySceneView() {
        if (viewer) {
          viewer.entities.removeAll()
          viewer._element.remove()
          viewer = null
        }
      }

      //加载中地大楼
      function addModel() {
        let url =
          'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/1.0/ZondyFaceModels/ZondyFaceModels.mcj'
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          url: url,
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DLayer)
        // 图层加载完毕
        M3DLayer.on('layerview-created', function (result) {
          getViewParams()
        })
      }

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

      //地图初始化函数
      function initViewer() {
        //初始化图层管理容器
        map = new zondy.Map()
        //初始化地图视图对象
        sceneView = new zondy.cesium.SceneView({
          //视图id
          viewId: 'mapgis-3d-viewer',
          //图层管理容器
          map: map,
          // 最小层级
          minZoom: minZoom,
          // 最大层级
          maxZoom: maxZoom
        })
        // 视角改变监听
        sceneView.on('view-change', function (result) {
          getViewParams()
        })
        //获取视图对象
        viewer = sceneView.getInnerView()
      }

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //加载天地图
        addTDT()
        //三维试图类构造完毕，添加一个模型
        addModel()
        //初始化示例UI操作
        initUI()
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          // 鼠标手势
          layui.form.on('select(cursor-select)', function (data) {
            sceneView.cursor = data.elem.value
          })

          // 监听中心点经、纬度
          $('#center-lon-input, #center-lat-input').on(
            'change',
            function (data) {
              // 视角跳转
              flyTo(
                Number($('#center-lon-input').val()),
                Number($('#center-lat-input').val())
              )
            }
          )

          // 监听minZoom
          $('#min-zoom-input').on('change', function (data) {
            minZoom = parseInt($('#min-zoom-input').val())
            // 销毁view
            destroySceneView()
            // 重新初始化
            init()
          })

          // 监听maxZoom
          $('#max-zoom-input').on('change', function (data) {
            maxZoom = parseInt($('#max-zoom-input').val())
            // 销毁view
            destroySceneView()
            // 重新初始化
            init()
          })
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 330px">
      <form class="layui-form" action="">
        <div class="sample-main-panel">
          <div class="layui-form-item">
            <label class="layui-form-label">鼠标手势：</label>
            <div class="layui-input-block">
              <select id="cursor-select" lay-filter="cursor-select">
                <option value="default" selected>default</option>
                <option value="pointer">pointer</option>
                <option value="move">move</option>
                <option value="crosshair">crosshair</option>
                <option value="text">text</option>
                <option value="wait">wait</option>
                <option value="help">help</option>
                <option value="not-allowed">not-allowed</option>
              </select>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">中心点：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="center-lon-input"
                value="0"
                autocomplete="off"
                class="layui-input"
              />
            </div>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="center-lat-input"
                value="0"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">最小层级：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="min-zoom-input"
                value="0"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">最大层级：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="max-zoom-input"
                value="0"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">当前层级：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="zoom-input"
                value="0"
                autocomplete="off"
                disabled
                readonly
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">地理范围：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="extent-xmin-input"
                value="0"
                autocomplete="off"
                disabled
                readonly
                class="layui-input"
              />
            </div>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="extent-ymin-input"
                value="0"
                autocomplete="off"
                disabled
                readonly
                class="layui-input"
              />
            </div>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="extent-xmax-input"
                value="0"
                autocomplete="off"
                disabled
                readonly
                class="layui-input"
              />
            </div>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="extent-ymax-input"
                value="0"
                autocomplete="off"
                disabled
                readonly
                class="layui-input"
              />
            </div>
          </div>
        </div>
      </form>
    </div>
    <div class="scale-div">
      <span class="scale-value">100米</span>
    </div>
    <style type="text/css">
      .layui-panel-left {
        position: absolute;
        top: 10px;
        left: 10px;
        color: #e1e1e1;
        background-color: rgb(44, 44, 44);
        border: none;
        padding: 10px;
        width: auto;
      }

      .sample-main-panel {
        border-bottom: none;
      }

      .layui-form-item:not(:last-child) {
        margin-bottom: 8px;
      }

      .layui-form-label {
        width: 100px;
      }

      .scale-div {
        width: 80px;
        height: 4px;
        position: absolute;
        bottom: 15px;
        left: 120px;
        color: #000;
        text-align: center;
        border-left: 1px solid #000;
        border-right: 1px solid #000;
        border-bottom: 3px solid #000;
      }

      .scale-value {
        position: relative;
        top: -15px;
      }

      .layui-form-select {
        width: 182px;
      }

      .layui-input:disabled {
        border-color: rgba(68, 68, 68, 1) !important;
        cursor: not-allowed;
      }
    </style>
  </body>
</html>
```
