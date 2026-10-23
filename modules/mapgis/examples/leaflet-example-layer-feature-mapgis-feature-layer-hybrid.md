# leaflet/example/layer/feature/mapgis-feature-layer-hybrid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/leaflet/example/layer/feature/mapgis-feature-layer-hybrid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>MapGIS要素图层-混合开发</title>
    <!--该库集成了leaflet与MapGIS IGServer for JavaScript脚本库-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.css"/>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.js"></script>
    <!--plugin库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-leaflet-plugin.min.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css" />
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <!--css-->
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      const { IGSTileLayer, IGSFeatureLayer } = zondy.layer
      const { RandomRenderer } = zondy.renderer
      const { RendererUtil } = zondy.util
      const { SimpleFillSymbol } = zondy.symbol
      const { initializeCRS, initializeOptions, FeatureLayerUtil } = zondy.leaflet.util
      // 初始化示例
      function init() {
        // 添加图层
        addLayer()
      }

      // 添加图层
      function addLayer(url) {
        // 构造一个IGS瓦片图层对象
        const layer = new IGSTileLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Tile/湖北省_4326_normal_3-10/TileServer'
        })
        // 加载元数据
        layer.load().then(function () {
          // 构造Leaflet地图视图的初始化参数
          const crs = initializeCRS(layer)
          const mapViewOptions = {
            // 地图视图参考系
            crs: crs,
            // 初始化中心点
            center: [31.147781205532336,112.21905099757561],
            // 初始化级数
            zoom: 6
          }
          // 构造Leaflet地图视图对象
          const map = L.map('mapgis-viewer', mapViewOptions)
          // 构造Leaflet瓦片图层的初始化参数
          const layerOptions = initializeOptions(layer)
          // 添加Leaflet瓦片图层到地图视图中
          new zondy.leaflet.layer.IGSTileLayer(layer.url, layerOptions).addTo(map)
          // 初始化一个Common层的要素图层
          const featureLayer = new IGSFeatureLayer({
            // 服务基地址
            url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer'
          })
          // 查询要素
          featureLayer.queryFeatures({
            // 要查询的子图层ID
            layerId: '0',
            // 查询要素结果的坐标系
            outSrs: 'EPSG:4326',
            // 查询要素数量
            resultRecordCount: 100000
          }).then((result) => {
            // 构造Leaflet的要素图层
            const featureLayerLeaflet = new zondy.leaflet.layer.FeatureLayer()
            // 将图层添加到Leaflet的地图视图中
            featureLayerLeaflet.addTo(map)
            // 获取要素集合
            const features = result.features
            // 将渲染器中的样式应用到要素上
            RendererUtil.updateRenderer(features, new RandomRenderer)
            // 循环绘制要素
            features.forEach((feature) => {
              // 将要素转化为Leaflet几何对象
              const graphic = FeatureLayerUtil.convertFeature(feature)
              // 绘制几何对象
              featureLayerLeaflet.addLayer(graphic)
            })
          })
        })
      }
    </script>
  </head>

  <body onload="init();">
    <div
      id="mapgis-viewer"
      style="position: absolute; display: flex; width: 100%; height: 100%"
    ></div>
  </body>
</html>
```
