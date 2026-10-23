# cesium/example/sceneControl/camera/point-rotate.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/camera/point-rotate.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>绕点旋转</title>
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
      //绕点旋转工具
      let rotatePointTool

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加天地图
        addTDT()
        //添加中地大楼模型
        addZondyBuilding()
        //初始化绕点旋转工具
        initRotateTool()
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

      //加载中地大楼
      function addZondyBuilding() {
        let url =
          'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D//1.0/ZondyFaceModels/ZondyFaceModels.mcj'
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          url: url,
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DLayer)
      }

      //初始化绕点旋转工具
      function initRotateTool() {
        // 定义绕点旋转对象
        rotatePointTool = new zondy.cesium.AnimationTool(viewer, {
          //类型指定为point
          toolType: 'point',
          //绕Z轴旋转角度，弧度值，初始化时有效。
          heading: 0,
          //绕Y轴旋转，弧度值，可通过纬度值转化，可实时更改。
          pitch: 0,
          //旋转速度，度/秒。注意speed属性只有在isLoop为true时生效
          speed: 10,
          //是否循环动画，true：一直循环，false：到结束时间就停止动画
          isLoop: true,
          //旋转中心点，设置为球心
          positions: new Cesium.Cartesian3(0, 0, 0),
          //也可指定特定点
          // positions: Cesium.Cartesian3.fromDegrees(108.96044700955785, 34.21796237686321, 60.99772929683282),
          //绕点旋转时，相机定位点的平移距离（沿着相机视角的相反方向）
          distance: 40000000,
          //绕点旋转时，移动鼠标，停止旋转
          moveToStop: true,
          //绕点旋转动画完成事件
          complete: function () {
            alert('完毕')
          }
        })
      }

      //开始旋转
      function start() {
        //更新旋转中心点
        let longitude = document.getElementById('longitude').value
        let latitude = document.getElementById('latitude').value
        let height = document.getElementById('height').value
        let positions = Cesium.Cartesian3.fromDegrees(
          Number(longitude),
          Number(latitude),
          Number(height)
        )
        rotatePointTool.positions = positions

        //更新旋转参数
        let pitch = document.getElementById('pitch').value
        let distance = document.getElementById('distance').value
        let speed = document.getElementById('speed').value
        rotatePointTool.pitch = pitch || rotatePointTool.pitch
        rotatePointTool.distance = distance || rotatePointTool.distance
        rotatePointTool.speed = speed || rotatePointTool.speed

        //开始旋转
        rotatePointTool.start()
      }

      //暂停旋转
      function pause() {
        rotatePointTool.pause = !rotatePointTool.pause
      }

      //绕球心旋转
      function rotateCenter() {
        //旋转中心点设置为球心
        rotatePointTool.positions = new Cesium.Cartesian3(0, 0, 0)
        //设置旋转距离
        rotatePointTool.distance = 20000000

        rotatePointTool.start()
      }

      //销毁旋转工具
      function destroy() {
        rotatePointTool.stop()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 868px">
      <div class="sample-main-panel">
        <span style="padding-right: 28px">中心点 - </span>
        <span class="sample-title">经度：</span>
        <input
          class="sample-input"
          type="number"
          id="longitude"
          value="114.4015"
        />
        <span class="sample-title">纬度：</span>
        <input
          class="sample-input"
          type="number"
          id="latitude"
          value="30.4665"
        />
        <span class="sample-title">高度：</span>
        <input class="sample-input" type="number" id="height" value="60" />
      </div>
      <div class="sample-main-panel">
        <span>旋转参数 - </span>
        <span class="sample-title">俯仰角：</span>
        <input class="sample-input" type="number" id="pitch" value="-0.3" />
        <span class="sample-title">距离：</span>
        <input class="sample-input" type="number" id="distance" value="1000" />
        <span class="sample-title">速度：</span>
        <input class="sample-input" type="number" id="speed" value="10" />
      </div>
      <div class="sample-button-panel">
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="start()"
        >
          开始旋转
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="pause()"
        >
          暂停旋转
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="rotateCenter()"
        >
          绕球心旋转
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="destroy()"
        >
          销毁工具
        </button>
      </div>
    </div>
  </body>
</html>
```
