# cesium/example/layer/tileLayer/mapgis-tile-hybrid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/tileLayer/mapgis-tile-hybrid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name='viewport' content='initial-scale=1,maximum-scale=1,user-scalable=no' />
    <title>MapGIS瓦片服务-混合接口</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <!--cesium样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Widgets/widgets.css" />
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/MapGIS/css/mapgis.css" />
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css" />
    <script>
      'use strict'
      // 全局变量
      let viewer, igsTileLayer, provider, cesiumLayer

      // MapGIS函数类
      const { IGSTileLayer } = zondy.layer
      const { MapGISTileServerImageryProvider } = zondy.cesium
      const { initializeOptions } = zondy.cesium.util

      // 定义瓦片地图服务的基地址
      const url = 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Tile/%E6%AD%A6%E6%B1%89%E5%B8%82_4547_custom_1-10/TileServer'

      // 创建瓦片地图图层对象
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/IGSTileLayer.html
      igsTileLayer = new IGSTileLayer({ url })

      // 通过initializeOptions方法构造provider
      function addTileLayer() {
        // 获取瓦片图层服务的元信息
        igsTileLayer.load().then((layer) => {
          // 获取provider的初始化参数
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/initializeOptions.html
          const options = initializeOptions(layer, viewer)
          // 构造provider对象
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/MapGISTileServerImageryProvider.html
          provider = new MapGISTileServerImageryProvider(options)
          // 添加图层到Cesium视图中
          cesiumLayer = viewer.imageryLayers.addImageryProvider(provider)
        })
      }

      // 飞到指定视角
      function flyTo() {
        viewer.camera.flyTo({
          destination: Cesium.Rectangle.fromDegrees(
            113.70355770441782,
            29.969824356577785,
            115.08798481692347,
            31.356958666350742
          ),
          duration: 2
        })
      }

      // 初始化球体
      function initViewer() {
        viewer = new Cesium.Viewer('mapgis-3d-viewer')
      }

      // 地图初始化函数
      function init() {
        // 初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 添加栅格图层
        addTileLayer()
        // 图层加载成功后的回调，视角定位到图层区域
        viewer.imageryLayers.layerAdded.addEventListener((event) => {
          flyTo()
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
  </body>
</html>
```
