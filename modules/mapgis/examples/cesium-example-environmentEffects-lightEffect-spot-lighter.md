# cesium/example/environmentEffects/lightEffect/spot-lighter.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/environmentEffects/lightEffect/spot-lighter.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>聚光源</title>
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
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/visual.css"
    />
    <script>
      'use strict'
      //取得jquery对象
      let $ = layui.$
      //颜色管理器对象
      let colorpicker = layui.colorpicker
      let slider = layui.slider
      // 定义三维视图的主要类
      let map, sceneView, viewer, scene
      // 定义聚光灯对象
      let spotLight

      function init() {
        //初始化三维球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 添加模型
        addIGSSceneLayer()
        //初始化示例UI
        initUI()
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
        scene = viewer.scene
      }

      // 添加模型数据
      function addIGSSceneLayer() {
        let url =
          'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/高级住所模型/SceneServer'
        let igsSceneLayer = new zondy.layer.IGSSceneLayer({
          url: url,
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
        map.add(igsSceneLayer)
      }

      // 添加光源
      function addLightBtnClicked() {
        // 移除上一次添加的光源
        removeLightBtnClicked()

        // 监听鼠标点击事件添加光源
        viewer.screenSpaceEventHandler.setInputAction(function (movement) {
          // 在模型上拾取一个点并偏移,保证光源距模型一定距离
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/Cesium.Viewer.html
          let end = viewer.scene.pickPosition(movement.position)
          let cartographic = Cesium.Cartographic.fromCartesian(end)
          let start = Cesium.Cartesian3.fromDegrees(
            Cesium.Math.toDegrees(cartographic.longitude),
            Cesium.Math.toDegrees(cartographic.latitude),
            cartographic.height + 100
          )

          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium/global.html?classFilter=SpotLight#SpotLight
          spotLight = new Cesium.SpotLight({
            // 光源位置
            position: start,
            // 光源覆盖距离
            distance: 150,
            // 聚光灯方向
            direction: Cesium.Cartesian3.subtract(
              end,
              start,
              new Cesium.Cartesian3()
            ),
            // 聚光灯颜色
            color: new Cesium.Color(1.0, 1.0, 1.0, 0.0),
            // 聚光灯强度
            intensity: 5.0,
            // 光线散射角度
            angle: Math.PI / 12,
            // 半影衰减百分比
            penumbra: 0.5
          })

          scene.addLight(spotLight)

          // 移除鼠标点击事件添加光源
          viewer.screenSpaceEventHandler.removeInputAction(
            Cesium.ScreenSpaceEventType.LEFT_CLICK
          )
        }, Cesium.ScreenSpaceEventType.LEFT_CLICK)
      }

      // 移除光源
      function removeLightBtnClicked() {
        // 移除光源
        scene.removeLight(spotLight)
      }

      //初始化示例UI
      function initUI() {
        //光源颜色
        colorpicker.render({
          elem: '#light-color',
          color: '#ffffff',
          done: function (color) {
            $('#light-color-input').val(color)
            if (Cesium.defined(spotLight))
              spotLight.color = Cesium.Color.fromCssColorString(color)
          }
        })
        // 光源散射角度
        slider.render({
          elem: '#light-angle',
          value: 15.0,
          min: 0.0,
          max: 90.0,
          step: 1,
          theme: 'rgb(102 147 251)',
          change: function (value) {
            if (Cesium.defined(spotLight))
              spotLight.angle = (Math.PI * Number(value)) / 180.0
          }
        })
        // 光源覆盖距离
        slider.render({
          elem: '#light-distance',
          value: 150.0,
          min: 0.0,
          max: 300.0,
          step: 10,
          theme: 'rgb(102 147 251)',
          change: function (value) {
            if (Cesium.defined(spotLight)) spotLight.distance = value
          }
        })
        // 光源强度
        slider.render({
          elem: '#light-intensity',
          value: 5.0,
          min: 0.0,
          max: 10.0,
          step: 1,
          theme: 'rgb(102 147 251)',
          change: function (value) {
            if (Cesium.defined(spotLight)) spotLight.intensity = value
          }
        })
        // 光源衰减
        slider.render({
          elem: '#light-decay',
          value: 2.0,
          min: 0.0,
          max: 10.0,
          step: 1,
          theme: 'rgb(102 147 251)',
          change: function (value) {
            if (Cesium.defined(spotLight)) spotLight.decay = value
          }
        })
        // 半影衰减百分比
        slider.render({
          elem: '#light-penumbra',
          value: 5.0,
          min: 0.0,
          max: 10.0,
          step: 1,
          theme: 'rgb(102 147 251)',
          change: function (value) {
            if (Cesium.defined(spotLight)) spotLight.penumbra = value * 0.1
          }
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="sample-main-panel">
          <div class="layui-form-item">
            <label class="layui-form-label">光源颜色</label>
            <div class="layui-input-inline">
              <input
                disabled
                type="text"
                value="#ffffff"
                placeholder="光源颜色"
                class="layui-input"
                id="light-color-input"
              />
            </div>
            <div class="layui-inline" style="left: -11px">
              <div id="light-color"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <div class="slideBarDiv">
              光线散射角度
              <div id="light-angle" class="demo-slider"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <div class="slideBarDiv">
              光源覆盖距离
              <div id="light-distance" class="demo-slider"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <div class="slideBarDiv">
              光源强度
              <div id="light-intensity" class="demo-slider"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <div class="slideBarDiv">
              衰减因子
              <div id="light-decay" class="demo-slider"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <div class="slideBarDiv">
              半影衰减百分比
              <div id="light-penumbra" class="demo-slider"></div>
            </div>
          </div>
        </div>
        <div class="sample-button-panel">
          <button
            onclick="addLightBtnClicked()"
            type="button"
            class="layui-btn layui-btn-normal"
          >
            添加光源
          </button>
          <button
            onclick="removeLightBtnClicked()"
            type="button"
            class="layui-btn layui-btn-normal"
          >
            移除光源
          </button>
        </div>
      </form>
    </div>
    <style>
      .layui-slider {
        top: -20px;
        width: 196px;
        left: 94px;
      }

      .sample-main-panel {
        height: auto;
      }
    </style>
  </body>
</html>
```
