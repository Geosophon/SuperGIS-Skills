# cesium/example/layer/tileLayer/arcgis-tile-native.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/tileLayer/arcgis-tile-native.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>ArcGIS瓦片服务-原生接口</title>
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
      // 全局变量
      let viewer

      // MapGIS函数类
      const { ArcGISTileServerImageryProvider } = zondy.cesium

      // 定义瓦片地图服务的基地址
      const url = 'https://services.arcgisonline.com/arcgis/rest/services/World_Terrain_Base/MapServer'

      // 加载ArcGIS瓦片图层
      async function addArcGISTileLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/ArcGISTileServerImageryProvider.html
        const provider = await ArcGISTileServerImageryProvider.fromUrl(url)
        viewer.imageryLayers.addImageryProvider(provider)
      }

      //飞到指定视角
      function flyTo() {
        //飞到指定视角
        viewer.camera.flyto({
          destination: Cesium.Cartesian3.fromDegrees(
            116.5258,
            41.8054,
            10000000
          ),
          duration: 2
        })
      }

      //初始化球体
      function initViewer() {
        viewer = new Cesium.Viewer('mapgis-3d-viewer')
      }

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 加载ArcGIS瓦片图层
        addArcGISTileLayer()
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
