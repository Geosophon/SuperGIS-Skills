# cesium/example/layer/vectorTile/arcgis-vector-tile-hybrid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/vectorTile/arcgis-vector-tile-hybrid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>ArcGIS矢量瓦片-混合接口</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      // 全局变量
      let viewer, arcgisVectorTileLayer, provider, cesiumLayer

      // MapGIS函数类
      const { ArcGISVectorTileLayer } = zondy.layer
      const { ArcGISVectorTileImageryProvider } = zondy.cesium
      const { initializeOptions } = zondy.cesium.util

      // 定义瓦片地图服务的基地址
      const url = 'https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer'

      // 创建矢量瓦片地图图层对象
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/ArcGISVectorTileLayer.html
      arcgisVectorTileLayer = new ArcGISVectorTileLayer({ url })

      // 通过initializeOptions方法构造provider
      function addVectorTileLayerFun1() {
        // 获取矢量瓦片图层服务的元信息
        arcgisVectorTileLayer.load().then((layer) => {
          // 获取provider的初始化参数
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/initializeOptions.html
          const options = initializeOptions(layer, viewer)
          // 构造provider对象
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/ArcGISVectorTileImageryProvider.html
          provider = new ArcGISVectorTileImageryProvider(options)
          // 添加图层到Cesium视图中
          cesiumLayer = viewer.imageryLayers.addImageryProvider(provider)
        })
      }

      // 飞到指定视角
      function flyTo() {
        // 跳转到指定范围
        viewer.camera.flyTo({
          destination: Cesium.Rectangle.fromDegrees(
            108.34522558193939,
            29.030019932784775,
            116.13094,
            33.273224
          ),
          duration: 2
        })
      }

      //初始化球体
      function initView() {
        //初始化地图视图对象
        viewer = new Cesium.Viewer('mapgis-3d-viewer')
      }

      // 初始化函数
      function init() {
        // 初始化球体
        initView()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 添加IGS地图图片图层
        addVectorTileLayerFun1()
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
