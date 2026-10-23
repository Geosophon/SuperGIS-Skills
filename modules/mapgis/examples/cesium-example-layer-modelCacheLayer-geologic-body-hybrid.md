# cesium/example/layer/modelCacheLayer/geologic-body-hybrid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/modelCacheLayer/geologic-body-hybrid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
  <title>三维图层--混合接口</title>
  <!--加载不同版本Cesium库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
  <!--plugin脚本库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
  <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
  <!--示例公共样式-->
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css" />
  <script>
    'use strict'
    //定义三维视图的主要类
    let map, sceneView, viewer
    const { initializeOptions } = zondy.cesium.util

    // 添加M3d缓存图层
    function addM3DModelCacheLayer() {
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/M3DModelCacheLayer.html
      let M3DLayer = new zondy.layer.M3DModelCacheLayer({
        // 服务基地址
        url: 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/1.0/钻孔分层点_Sur_000_Ent/钻孔分层点_Sur_000_Ent.mcj'
      })
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/initializeOptions.html
      const options = initializeOptions(M3DLayer, viewer)
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/MapGISM3DSet.html
      zondy.cesium.MapGISM3DSet.fromUrl(options.url, options).then(m3dset => {
        const boundingSphere = m3dset.boundingSphere
        const orientation = new Cesium.HeadingPitchRange(0.0, -0.5, boundingSphere.radius * 2.5)
        viewer.camera.flyToBoundingSphere(boundingSphere, {
          duration: 0,
          offset: orientation
        });
        viewer.scene.primitives.add(m3dset)
      });
    }

    //构造三维视图类（视图容器div的id，三维视图设置参数）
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
      //设置球体初始透明度
      viewer.scene.globe.show = false
      // 针对cesium10.7.4.10版本隐藏大气环境光
      if (viewer.scene.skyAtmosphere) {
        viewer.scene.skyAtmosphere.show = false;
      }
      if (viewer.scene.sun.show) {
        viewer.scene.sun.show = false;
      }
      if (viewer.scene.moon.show) {
        viewer.scene.moon.show = false;
      }
      if (viewer.scene.globe.showGroundAtmosphere) {
        viewer.scene.globe.showGroundAtmosphere = false;
      }
    }

    //地图初始化函数
    function init() {
      //初始化球体
      initViewer()
      //创建切换Cesium版本的按钮
      createChangeTab()
      //添加M3dServer缓存图层
      addM3DModelCacheLayer()
    }
  </script>
</head>

<body onload="init()">
  <div id="mapgis-3d-viewer"></div>
</body>
</html>
```
