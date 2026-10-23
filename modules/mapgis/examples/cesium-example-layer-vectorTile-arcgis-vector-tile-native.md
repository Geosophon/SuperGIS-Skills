# cesium/example/layer/vectorTile/arcgis-vector-tile-native.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/vectorTile/arcgis-vector-tile-native.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>ArcGIS矢量瓦片-原生接口</title>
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
      let viewer

      // MapGIS函数类
      const { ArcGISVectorTileImageryProvider } = zondy.cesium

      // 定义瓦片地图服务的基地址
      const url = 'https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer'

      // 加载IGS矢量瓦片地图服务
      async function addVectorTileLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/ArcGISVectorTileImageryProvider.html
        const provider = await ArcGISVectorTileImageryProvider.fromUrl(url, {
          // 必须要传入场景对象
          scene: viewer.scene
        })
        viewer.imageryLayers.addImageryProvider(provider)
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
        addVectorTileLayer()
      }
    </script>
</head>

<body onload="init()">
<div id="mapgis-3d-viewer"></div>
</body>
</html>
```
