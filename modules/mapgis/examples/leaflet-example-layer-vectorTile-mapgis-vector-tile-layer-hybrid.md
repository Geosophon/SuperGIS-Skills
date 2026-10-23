# leaflet/example/layer/vectorTile/mapgis-vector-tile-layer-hybrid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/leaflet/example/layer/vectorTile/mapgis-vector-tile-layer-hybrid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>MapGIS矢量瓦片图层-混合开发</title>
    <!--mapboxgl库，矢量瓦片需要依赖该库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.js"></script>
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.css"
    />
    <!--该库集成了leaflet与MapGIS IGServer for JavaScript脚本库-->
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.css"
    />
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.js"></script>
    <!--plugin库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-leaflet-plugin.min.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"
    />
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"
    />
    <!--css-->
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      let map
      let layer4326 =
        'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/VectorTile/湖北省4326矢量瓦片/VectorTileServer'
      let layer3857 =
        'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/VectorTile/湖北省3857矢量瓦片/VectorTileServer'
      let layerCustom =
        'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/VectorTile/武汉市4547矢量瓦片/VectorTileServer'
      const { IGSVectorTileLayer } = zondy.layer
      const { initializeCRS, initializeOptions } = zondy.leaflet.util
      // 初始化示例
      function init() {
        // 初始化UI功能
        initUI()
        // 添加图层
        addLayer(layer4326)
      }

      // 添加图层
      function addLayer(url) {
        // 构造一个IGS瓦片图层对象
        const layer = new IGSVectorTileLayer({
          // 服务基地址
          url: url
        })
        // 加载元数据
        layer.load().then(function () {
          // 构造Leaflet地图视图的初始化参数
          const crs = initializeCRS(layer)
          const mapViewOptions = {
            // 地图视图参考系
            crs: crs,
            // 初始化中心点
            center: [31.147781205532336, 112.21905099757561],
            // 初始化级数
            zoom: 7
          }
          // 构造Leaflet地图视图对象
          map = L.map('mapgis-viewer', mapViewOptions)
          // 构造Leaflet瓦片图层的初始化参数
          const layerOptions = initializeOptions(layer)
          // 添加Leaflet瓦片图层到地图视图中
          new zondy.leaflet.layer.VectorTileLayer(layerOptions).addTo(map)
          // 跳转到对应位置
          const extent = layerOptions.crsOptions.extent
          const p1 = crs.unproject({
            x: extent.xmin,
            y: extent.ymax
          })
          const p2 = crs.unproject({
            x: extent.xmax,
            y: extent.ymin
          })
          map.fitBounds([
            [p2.lat, p1.lng],
            [p1.lat, p2.lng]
          ])
        })
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          //切换加载类型
          layui.form.on('select(chooseLayer)', function (data) {
            // 切换图层时，销毁视图
            if (map) {
              // 销毁视图
              map.remove()
              // 添加对应图层
              switch (data.value) {
                case '4326':
                default:
                  addLayer(layer4326)
                  break
                case '3857':
                  addLayer(layer3857)
                  break
                case 'custom':
                  addLayer(layerCustom)
                  break
              }
            }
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
    <!--  示例UI  -->
    <div class="layui-panel layui-panel-right" style="width: 300px">
      <form class="layui-form" action="">
        <div class="layui-form-item" style="margin-bottom: 10px">
          <label class="layui-form-label">图层切换</label>
          <div class="layui-input-block layui-input-block-select">
            <select
              id="chooseLayer"
              name="chooseLayer"
              lay-filter="chooseLayer"
            >
              <option value="4326">4326坐标系图层</option>
              <option value="3857">3857坐标系图层</option>
              <option value="custom">自定义坐标系图层</option>
            </select>
          </div>
        </div>
      </form>
    </div>
  </body>
</html>
```
