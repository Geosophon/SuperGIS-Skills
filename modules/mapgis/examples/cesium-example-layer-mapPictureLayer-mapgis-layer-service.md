# cesium/example/layer/mapPictureLayer/mapgis-layer-service.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/mapPictureLayer/mapgis-layer-service.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>MapGIS图层服务</title>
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
      let map, sceneView

      //加载IGS矢量瓦片图层
      function addIGSFeatureLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/IGSFeatureLayer.html
        let igsFeatureLayer = new zondy.layer.IGSFeatureLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/mrfs/layer',
          gdbp: 'gdbp://MapGISLocalPlus/ClientTheme/ds/epsg4326/sfcls/湖北省边界2',
          definitionExpression: 'mpPerimeter > 1',
          // 渲染模式，可选服务器端渲染'server' 和 客户端渲染 'client'
          renderMode: 'server'
        })
        map.add(igsFeatureLayer)
        // 图层加载完毕
        igsFeatureLayer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
          //飞到指定视角
          flyTo()
        })
      }

      //飞到指定视角
      function flyTo() {
        sceneView.goTo({
          center: [112.6816, 31.1085, 800000]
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
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //加载IGS矢量瓦片图层
        addIGSFeatureLayer()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
  </body>
</html>
```
