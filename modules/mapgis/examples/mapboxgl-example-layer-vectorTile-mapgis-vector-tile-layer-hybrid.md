# mapboxgl/example/layer/vectorTile/mapgis-vector-tile-layer-hybrid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/layer/vectorTile/mapgis-vector-tile-layer-hybrid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
  <title>MapGIS矢量瓦片图层-混合开发</title>
  <!--引入Mapboxgl库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.js"></script>
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.css" />
  <!--plugin脚本库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-mapboxgl-plugin.min.js"></script>
  <!--示例公共样式-->
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css" />
  <script>
    'use strict'
    let view
    const { IGSVectorTileLayer } = zondy.layer
    const { initializeOptions, initializeCRS } = zondy.mapboxgl.util

    // 初始地图视图
    function initViewer() {
      const layer = new IGSVectorTileLayer({
        // 服务基地址
        url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/VectorTile/湖北省3857矢量瓦片/VectorTileServer'
      })
      // 加载图层元数据
      layer.load().then(() => {
        // 通过图层构建CRS
        const crs = initializeCRS(layer)
        // 创建view
        view = new mapboxgl.Map({
          // 容器ID
          container: 'mapgis-viewer',
          // 地图视图坐标系ID
          crs: crs,
          // 设置视图范围
          maxBounds: [[108.34522558193939, 29.030019932784775], [116.13094, 33.273224]],
          // 矢量瓦片样式
          style: {
            // 矢量瓦片版本号
            version: 8,
            // 数据源
            sources: {},
            // 数据图层
            layers: [],
            // 矢量瓦片字体
            glyphs: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/VectorTile/湖北省3857矢量瓦片/VectorTileServer/fonts/{fontstack}?range={range}.pbf&f=pbf',
            // 矢量瓦片雪碧图
            sprite: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/VectorTile/湖北省3857矢量瓦片/VectorTileServer/sprites/sprite'
          }
        })
        // 构建mapboxgl引擎需要的样式
        const style = initializeOptions(layer)
        view.on('style.load', function(){
          // 添加到mapboxgl地图对象中
          addStyleToMapboxglMap(style)
        })
      })
    }

    // 添加到mapboxgl地图对象中
    function addStyleToMapboxglMap(style) {
      const { sources, layers } = style
      const sourcesArr = Object.entries(sources)
      for (let i = 0; i < sourcesArr.length; i++) {
        const sourceArr = sourcesArr[i]
        view.addSource(sourceArr[0], sourceArr[1])
      }
      for (let j = 0; j < layers.length; j++) {
        view.addLayer(layers[j])
      }
      return true
    }

    // 地图初始化函数
    function init() {
      // 初始地图视图
      initViewer()
    }
  </script>
</head>

<body onload="init()">
  <div id="mapgis-viewer"></div>
</body>

</html>
```
