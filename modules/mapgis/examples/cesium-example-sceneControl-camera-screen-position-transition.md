# cesium/example/sceneControl/camera/screen-position-transition.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/camera/screen-position-transition.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>坐标互转</title>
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
      let handler

      //增加Cesium的ScreenSpaceEventHandler中的左键、移动、右键三个鼠标事件。
      function getPosition() {
        handler = new Cesium.ScreenSpaceEventHandler(viewer.scene.canvas)
        //鼠标左击
        handler.setInputAction(function (movement) {
          // 屏幕坐标
          let screenPosition = movement.position
          console.log('屏幕坐标1：', screenPosition)

          // 地理坐标（经纬度坐标），toMap屏幕坐标转地理坐标
          let coordinates = sceneView.toMap(screenPosition).coordinates
          document.getElementById('cartographic-lon').value =
            'lon:' + coordinates[0]
          document.getElementById('cartographic-lat').value =
            'lat:' + coordinates[1]
          console.log('地理坐标：', coordinates)

          // 高度
          let height = coordinates[2]
          document.getElementById('height').value = height

          // 屏幕坐标，toScreen地理坐标转屏幕坐标
          screenPosition = sceneView.toScreen(
            new zondy.geometry.Point({ coordinates: coordinates })
          )
          document.getElementById('screen-position-x').value =
            'x:' + screenPosition.x
          document.getElementById('screen-position-y').value =
            'y:' + screenPosition.y
          console.log('屏幕坐标2：', screenPosition)

          // 笛卡尔坐标
          let cartesian = Cesium.Cartesian3.fromDegrees(
            coordinates[0],
            coordinates[1],
            coordinates[2],
            Cesium.Ellipsoid.WGS84,
            new Cesium.Cartesian3()
          )
          document.getElementById('cartesian-x').value = 'x:' + cartesian.x
          document.getElementById('cartesian-y').value = 'y:' + cartesian.y
        }, Cesium.ScreenSpaceEventType.LEFT_CLICK)
      }

      //添加地形数据
      function addTerrain() {
        let url =
          'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/TwTerrain/SceneServer'
        let demLayer = new zondy.layer.IGSSceneLayer({
          url: url,
          // 是否自动定位
          autoReset: false
        })
        map.add(demLayer)
        // 图层加载完毕
        demLayer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
          //飞到指定视角
          flyToTerrain()
        })
      }

      //定位到地形
      function flyToTerrain() {
        sceneView.flyTo({
          center: [121.0076, 23.3814, 9000.0],
          orientation: {
            pitch: Cesium.Math.toRadians(-35.0)
          }
        })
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

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //加载天地图
        addTDT()
        //添加地形
        addTerrain()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-left">
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-normal"
        onclick="getPosition()"
      >
        拾取屏幕坐标
      </button>
    </div>
    <div class="layui-panel layui-panel-right" style="width: 330px">
      <form class="layui-form" action="">
        <div class="sample-main-panel">
          <div class="layui-form-item">
            <label class="layui-form-label">屏幕坐标值：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="screen-position-x"
                value="0"
                type="text"
                readonly
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
            <div class="layui-input-block">
              <input
                id="screen-position-y"
                value="0"
                type="text"
                readonly
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">笛卡尔坐标值：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="cartesian-x"
                value="0"
                type="text"
                readonly
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
            <div class="layui-input-block">
              <input
                id="cartesian-y"
                value="0"
                type="text"
                readonly
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">经纬度坐标值：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="cartographic-lon"
                value="0"
                type="text"
                readonly
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
            <div class="layui-input-block">
              <input
                id="cartographic-lat"
                value="0"
                type="text"
                readonly
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">高度值：</label>
            <div class="layui-input-block" style="margin-bottom: 6px">
              <input
                id="height"
                value="0"
                type="text"
                readonly
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
        </div>
      </form>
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
    </style>
  </body>
</html>
```
