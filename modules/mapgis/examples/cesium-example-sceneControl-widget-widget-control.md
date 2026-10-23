# cesium/example/sceneControl/widget/widget-control.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/widget/widget-control.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>控件使用</title>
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
      let sceneView, map, viewer

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //飞到指定视角
        flyTo()
      }

      function initViewer() {
        //初始化图层管理容器
        map = new zondy.Map()
        //初始化地图视图对象
        sceneView = new zondy.cesium.SceneView({
          //视图id
          viewId: 'mapgis-3d-viewer',
          //图层管理容器
          map: map,
          //Cesium场景视图的初始化参数
          extensionOptions: {
            geocoder: true,
            homeButton: true,
            sceneModePicker: true,
            navigationHelpButton: true,
            shouldAnimate: true,
            timeline: true,
            fullscreenButton: true,
            vrButton: true
          }
        })
      }

      //飞到指定视角
      function flyTo() {
        sceneView.goTo({
          center: [116.5258, 41.8054, 20000000]
        })
      }

      layui.use(function () {
        var layer = layui.layer,
          $ = layui.jquery,
          form = layui.form
        form.on('switch(geocoder)', function (data) {
          document.querySelector(
            '.cesium-viewer-geocoderContainer'
          ).style.display = data.elem.checked ? 'inline-block' : 'none'
        })
        form.on('switch(homeButton)', function (data) {
          document.querySelector('.cesium-home-button').style.display = data
            .elem.checked
            ? 'inline-block'
            : 'none'
        })
        form.on('switch(sceneModePicker)', function (data) {
          document.querySelector(
            '.cesium-sceneModePicker-wrapper'
          ).style.display = data.elem.checked ? 'inline-block' : 'none'
        })
        form.on('switch(navigationHelpButton)', function (data) {
          document.querySelector(
            '.cesium-navigationHelpButton-wrapper'
          ).style.display = data.elem.checked ? 'inline-block' : 'none'
        })
        form.on('switch(animation)', function (data) {
          document.querySelector(
            '.cesium-viewer-animationContainer'
          ).style.display = data.elem.checked ? 'inline-block' : 'none'
        })
        form.on('switch(timeline)', function (data) {
          document.querySelector(
            '.cesium-viewer-timelineContainer'
          ).style.display = data.elem.checked ? 'inline-block' : 'none'
        })
        form.on('switch(vrButton)', function (data) {
          document.querySelector('.cesium-vrButton').style.display = data.elem
            .checked
            ? 'inline-block'
            : 'none'
        })
        form.on('switch(fullscreenButton)', function (data) {
          document.querySelector(
            '.cesium-viewer-fullscreenContainer'
          ).style.display = data.elem.checked ? 'inline-block' : 'none'
        })
      })
    </script>
    <style>
      .layui-form-label {
        width: 100px;
      }

      .layui-panel-right {
        top: 10px;
        left: 10px;
      }
    </style>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <form
        class="layui-form sample-main-panel"
        style="border-bottom: none"
        action=""
      >
        <!-- 基础控件 -->
        <div class="layui-form-item">
          <label class="layui-form-label">地理编码器</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="geocoder"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">Home按钮</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="homeButton"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">场景控制器</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="sceneModePicker"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">导航帮助按钮</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="navigationHelpButton"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">动画</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="animation"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">时间轴</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="timeline"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">VR按钮</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="vrButton"
              lay-skin="switch"
              lay-text="显示|隐藏"
              checked
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">全屏按钮</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="fullscreenButton"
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
