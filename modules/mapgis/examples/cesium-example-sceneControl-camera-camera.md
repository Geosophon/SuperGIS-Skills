# cesium/example/sceneControl/camera/camera.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/camera/camera.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>相机</title>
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
      let map, sceneView, viewer

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 飞行至某一点
        flyToPoints()
        //加载天地图
        addTDT()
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
          map: map
        })
        //获取视图对象
        viewer = sceneView.getInnerView()
      }

      //加载天地图
      function addTDT() {
        let TDTLayer1 = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/vec_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(TDTLayer1)
        let TDTLayer2 = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/cva_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(TDTLayer2)
      }

      // 初始化示例UI操作
      function initUI() {
        layui.use(function () {
          var form = layui.form
          //监听选择框
          form.on('select(mode)', function (data) {
            //切换相机选项
            switch (data.value) {
              case '0':
                // 飞行至某一点
                flyToPoints()
                break
              case '1':
                // 飞行至某区域
                flyToArea()
                break
              case '2':
                // 设置相机点
                setViewPoints()
                break
              case '3':
                // 设置相机区域
                setViewArea()
                break
              case '4':
                // 连续飞行多个点
                flyPath(0)
                break
              case '5':
                // 获取当前视角信息
                getViewInfo()
                break
              default:
                // 飞行至某一点
                flyToPoints()
                break
            }
          })
        })
      }

      // 飞行至某一点
      function flyToPoints() {
        sceneView.flyTo({
          center: [114.35231209, 30.53542614, 5000.0], // 摄像机在WGS84坐标中的最终位置
          duration: 2, // 持续时间
          orientation: {
            heading: Cesium.Math.toRadians(0), //方位角
            pitch: Cesium.Math.toRadians(-90), //俯仰角
            roll: Cesium.Math.toRadians(0) //翻滚角
          }
        })
      }

      // 飞行至某区域
      function flyToArea() {
        sceneView.flyTo({
          extent: new zondy.geometry.Extent({
            xmin: 113.683333,
            ymin: 29.966667,
            xmax: 115.083333,
            ymax: 31.366667
          })
        })
      }

      // 设置相机点，没有飞行过程，是立即生效
      function setViewPoints() {
        // 先取消飞行
        cancelFlight()
        sceneView.flyTo({
          center: [114.40782845, 30.51011682, 5000.0], // 摄像机在WGS84坐标中的最终位置
          duration: 0, // 持续时间
          orientation: {
            heading: Cesium.Math.toRadians(0), //方位角
            pitch: Cesium.Math.toRadians(-90), //俯仰角
            roll: Cesium.Math.toRadians(0) //翻滚角
          }
        })
      }

      // 设置相机区域，没有飞行过程，是立即生效
      function setViewArea() {
        // 先取消飞行
        cancelFlight()
        sceneView.flyTo({
          extent: new zondy.geometry.Extent({
            xmin: 120.86667,
            ymin: 30.66667,
            xmax: 122.2,
            ymax: 31.883333
          }),
          duration: 0
        })
      }

      // 连续飞行多个点
      let path = [
        [116.5153, 29.9889, 4000],
        [120.7996, 23.1996, 10000],
        [114.301, 30.507, 10000000],
        [-111.76, 37.309, 1000000],
        [125.368, 43.862, 2000],
        [125.368, 43.862, 10000000]
      ]
      let orientation = [-90, -90, -90, -90, -90, -90]

      function flyPath(index) {
        if (index > path.length) return
        sceneView.flyTo({
          center: [path[index][0], path[index][1], path[index][2]], // 摄像机在WGS84坐标中的最终位置
          duration: 5, // 持续时间
          orientation: {
            pitch: Cesium.Math.toRadians(orientation[index]) //俯仰角
          },
          // 完成飞行后的回调函数，连续飞行的关键函数
          complete: () => {
            index++
            if (index < path.length) {
              flyPath(index)
            }
          }
        })
      }

      // 获取当前视角信息
      function getViewInfo() {
        // 取消飞行定位
        cancelFlight()
        let longitude = Cesium.Math.toDegrees(
          viewer.camera.positionCartographic.longitude
        ) // 经度
        let latitude = Cesium.Math.toDegrees(
          viewer.camera.positionCartographic.latitude
        ) // 纬度
        let height = viewer.camera.positionCartographic.height // 高度
        let heading = Cesium.Math.toDegrees(viewer.camera.heading) // 方向角
        let pitch = Cesium.Math.toDegrees(viewer.camera.pitch) // 俯仰角

        // 弹框展示信息
        layer.open({
          type: 1,
          skin: 'layui-layer-view-info',
          title: false,
          shadeClose: true,
          content: `
              <div>lat：${longitude}</div>
              <div>lng：${latitude}</div>
              <div>alt：${height}</div>
              <div>heading：${heading}</div>
              <div>pitch：${pitch}</div>
             `
        })
      }

      // 取消飞行定位
      function cancelFlight() {
        viewer.camera.cancelFlight()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label">相机选项</label>
          <div class="layui-input-block" style="width: 180px">
            <select name="mode" lay-verify="required" lay-filter="mode">
              <option value="0" selected>飞行至某一点</option>
              <option value="1">飞行至某区域</option>
              <option value="2">设置相机点</option>
              <option value="3">设置相机区域</option>
              <option value="4">按序飞行多个位置</option>
              <option value="5">获取当前视角信息</option>
            </select>
          </div>
        </div>
      </form>
    </div>
    <style>
      .layui-layer-hui .layui-layer-content {
        text-align: left;
      }

      .layui-layer-view-info {
        background: rgba(0, 0, 0, 0.7);
        color: #fff;
        padding: 16px;
        font-size: 15px;
      }
    </style>
  </body>
</html>
```
