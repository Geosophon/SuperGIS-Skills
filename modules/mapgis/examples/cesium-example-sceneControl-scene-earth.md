# cesium/example/sceneControl/scene/earth.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/scene/earth.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>显示模式</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>

    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer
      // 商标缩放倍数，场景视图初始化时生效
      let logoScale = 3
      //取得jquery对象
      let $ = layui.$

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //初始化示例UI操作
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
          map: map,
          // 商标缩放倍数，场景视图初始化时生效
          logoScale: logoScale,
          //Cesium场景视图的初始化参数
          extensionOptions: {
            useBrowserRecommendedResolution: false,
          }
        })
        viewer = sceneView.getInnerView()
        //显示鼠标位置
        viewer.showPosition()
      }

      //初始化示例UI操作
      function initUI() {
        if (localStorage.currentCesiumVersion === '10.7.2.10') {
          var uniqueParamDoms = document.getElementsByClassName('uniqueParam')
          for (var i= 0; i<uniqueParamDoms.length; i++) {
            if (uniqueParamDoms[i].style) {
              uniqueParamDoms[i].style.display='none'
            }
          }
        } else {
          document.getElementById('logoScale').innerText = logoScale
        }
        layui.use(function () {
          var form = layui.form
          //监听选择框
          form.on('select(mode)', function (data) {
            // 切换地球的显示模式，三维：SCENE3D;二维：SCENE2D；哥伦布模式（2.5D）：COLUMBUS_VIEW;
            // 默认显示三维模式SCENE3D
            viewer.scene.mode = Cesium.SceneMode[data.value]
            if (data.value === 'SCENE3D') {
              $('.layui-form-item-rotate').show()
              $('.layui-form-item-translate').hide()
            } else {
              $('.layui-form-item-rotate').hide()
              $('.layui-form-item-translate').show()
            }
          })

          // 是否允许地球旋转
          // 默认允许旋转
          form.on('switch(rotate)', function (data) {
            viewer.scene.screenSpaceCameraController.enableRotate =
              data.elem.checked
          })

          // 是否允许地球平移
          // 默认允许平移
          form.on('switch(translate)', function (data) {
            viewer.scene.screenSpaceCameraController.enableTranslate =
              data.elem.checked
          })

          // 是否显示鼠标的经纬度等位置信息
          form.on('switch(position)', function (data) {
            if (data.elem.checked) {
              viewer.showPosition()
            } else {
              viewer.hidePosition()
            }
          })
        })
        $('.layui-form-item-translate').hide()
      }
    </script>
    <style>
      .layui-form-label {
        width: 100px;
      }
      .logo-text {
        text-align: center;
        line-height: 34px;
        width: 60px;
      }
    </style>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item uniqueParam">
          <label class="layui-form-label">商标缩放倍数</label>
          <div class="layui-input-block logo-text" id="logoScale"></div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">显示模式</label>
          <div class="layui-input-block" style="width: 160px">
            <select name="mode" lay-verify="required" lay-filter="mode">
              <option value="SCENE3D" selected>三维模式</option>
              <option value="SCENE2D">二维模式</option>
              <option value="COLUMBUS_VIEW">哥伦布模式</option>
            </select>
          </div>
        </div>
        <div class="layui-form-item layui-form-item-rotate">
          <label class="layui-form-label">地球旋转操作</label>
          <div class="layui-input-block" style="margin-top: 2px">
            <input
              type="checkbox"
              lay-filter="rotate"
              lay-skin="switch"
              lay-text="开启|关闭"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item layui-form-item-translate">
          <label class="layui-form-label">地球平移操作</label>
          <div class="layui-input-block" style="margin-top: 2px">
            <input
              type="checkbox"
              lay-filter="translate"
              lay-skin="switch"
              lay-text="开启|关闭"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label" style="width: 100px"
            >显示鼠标位置</label
          >
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="position"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
      </form>
    </div>
  </body>
</html>
```
