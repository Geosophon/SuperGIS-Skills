# cesium/example/layer/terrain/stk-terrain-native.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/terrain/stk-terrain-native.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
  <title>STK地形缓存--原生接口</title>
  <!--加载不同版本Cesium库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
  <!--plugin脚本库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
  <!--示例公共样式-->
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css" />
  <script>
    'use strict'
    //定义三维视图的主要类
    let viewer

    // 添加地形缓存图层
    async function addTerrainCacheLayer() {
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/CesiumTerrainProvider.html
      viewer.scene.terrainProvider = await zondy.cesium.CesiumTerrainProvider.fromUrl('http://YOUR_MAPGIS_HOST:8200/3DData/TerrainCache/HubeiTerrain/')
      viewer.camera.flyTo({
        destination: Cesium.Cartesian3.fromDegrees(110.31, 31.48, 3000), //经度，纬度，视角高度
        orientation: {
          heading: Cesium.Math.toRadians(60), //方位角
          pitch: Cesium.Math.toRadians(-15), //俯仰角
          roll: 0, //翻滚角
        },
        duration: 0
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
      //添加STK地形
      addTerrainCacheLayer()
    }
  </script>
</head>

<body onload="init()">
  <div id="mapgis-3d-viewer"></div>
</body>
</html>
```
