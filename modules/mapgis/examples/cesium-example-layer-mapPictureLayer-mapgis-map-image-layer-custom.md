# cesium/example/layer/mapPictureLayer/mapgis-map-image-layer-custom.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/mapPictureLayer/mapgis-map-image-layer-custom.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>MapGIS地图服务-自定义坐标系</title>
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
      let map, sceneView, igsMapImageLayer

      // 添加IGS地图图层
      function addIGSMapImageLayer(httpMethods) {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/IGSMapImageLayer.html
        igsMapImageLayer = new zondy.layer.IGSMapImageLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/武汉市4547/MapServer',
          httpMethod: httpMethods || 'GET'
        })
        map.add(igsMapImageLayer)
        // 图层加载完毕
        igsMapImageLayer.on(
          zondy.enum.LayerEventType.layerViewCreated,
          function (result) {
            console.log('加载完毕:', result.layer)
            //飞到指定视角
            flyTo()
          }
        )
      }

      //飞到指定视角
      function flyTo() {
        sceneView.goTo({
          center: [114.31, 30.7, 190000]
        })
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
      }

      //地图初始化函数
      function init() {
        // 初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 添加IGS地图图层
        addIGSMapImageLayer()
        //初始化示例UI操作
        initUI()
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          var form = layui.form
          //监听选择框
          form.on('select(mode)', function (data) {
            // 切换地图服务的HTTP请求方式，GET请求：GET;POST请求：POST；
            // 默认请求方式为GET
            map.remove(igsMapImageLayer)
            addIGSMapImageLayer(data.value)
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
          <label class="layui-form-label">HTTP请求方式</label>
          <div class="layui-input-block" style="width: 200px">
            <select name="mode" lay-verify="required" lay-filter="mode">
              <option value="GET" selected>GET</option>
              <option value="POST">POST</option>
            </select>
          </div>
        </div>
      </form>
    </div>
    <style>
      .layui-panel-right {
        width: 340px;
      }
      .layui-form-label {
        width: 95px;
      }
    </style>
  </body>
</html>
```
