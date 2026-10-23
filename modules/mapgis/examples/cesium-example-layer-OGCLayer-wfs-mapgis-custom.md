# cesium/example/layer/OGCLayer/wfs-mapgis-custom.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/OGCLayer/wfs-mapgis-custom.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>WFS图层 - 自定义坐标系</title>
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
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类
      let map,
        sceneView,
        wfsLayerPoint,
        wfsLayerLine,
        wfsLayerPolygon,
        igsTileLayer
      // 获取构造函数
      const {
        Map,
        layer,
        Feature,
        Color,
        renderer
      } = zondy
      const { WFSLayer, IGSTileLayer } = layer
      const { SimpleLineSymbol, SimpleMarkerSymbol, SimpleFillSymbol } = zondy.symbol
      const { SimpleRenderer } = renderer

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 添加瓦片图层
        addIGSTileLayer()
        // 添加WFS图层
        setTimeout(() => {
          addWFSLayer()
        }, 1000)
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        sceneView = new SceneView({
          // 视图id
          viewId: 'mapgis-3d-viewer',
          // 图层管理容器
          map: map
        })
      }

      // 添加瓦片图层
      function addIGSTileLayer() {
        // 创建IGSTile图层
        igsTileLayer = new IGSTileLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Tile/武汉市_4547_custom_1-10/TileServer'
        })
        // 添加到地图容器
        map.add(igsTileLayer)

        // 图层加载完毕
        igsTileLayer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
          sceneView.goTo({
            layer: result.layer
          })
        })
      }

      // 添加WFS图层
      function addWFSLayer() {
        // 创建wfs的区图层
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/WFSLayer.html
        wfsLayerPolygon = new WFSLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/WFSServer',
          // 指定图层id
          sublayerId: 'Map_湖北省4326:t8',
          // 设置渲染样式-统一专题图
          renderer: new SimpleRenderer({
            // 区填充样式
            symbol: new SimpleFillSymbol({
              // 填充颜色
              color: new Color(1, 1, 244),
              // 外边线样式
              outline: new SimpleLineSymbol({
                // 外边线颜色
                color: new Color(255, 1, 1),
                // 外边线宽度
                width: 2
              })
            })
          })
        })
        // 添加wfs图层
        map.add(wfsLayerPolygon)

        // 创建wfs的线图层
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/WFSLayer.html
        wfsLayerLine = new WFSLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/WFSServer',
          // 指定图层id
          sublayerId: 'Map_湖北省4326:t18',
          // 设置渲染样式-统一专题图
          renderer: new SimpleRenderer({
            // 线样式
            symbol: new SimpleLineSymbol({
              // 外边线颜色
              color: new Color(1, 212, 255),
              // 外边线宽度
              width: 2
            })
          })
        })
        // 添加wfs图层
        map.add(wfsLayerLine)

        // 创建wfs的点图层
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/WFSLayer.html
        wfsLayerPoint = new WFSLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/WFSServer',
          // 指定图层id
          sublayerId: 'Map_湖北省4326:t70',
          // 设置渲染样式-统一专题图
          renderer: new SimpleRenderer({
            // 因为该数据的几何类型为区，因此设置区样式
            symbol: new SimpleMarkerSymbol({
              // 半径
              size: 20,
              // 填充颜色
              color: new Color(0, 0, 255),
              // 外边线样式
              outline: new SimpleLineSymbol({
                // 外边线颜色
                color: new Color(255, 102, 25),
                // 外边线宽度
                width: 2
              })
            })
          })
        })
        // 添加wfs图层
        map.add(wfsLayerPoint)
      }

      // 修改透明度
      function changeOpacity() {
        wfsLayerPoint.opacity = Number(document.getElementById('opacity').value)
        wfsLayerLine.opacity = Number(document.getElementById('opacity').value)
        wfsLayerPolygon.opacity = Number(
          document.getElementById('opacity').value
        )
      }

      // 显示或隐藏图层
      function changeVisible() {
        wfsLayerPoint.visible = !wfsLayerPoint.visible
        wfsLayerLine.visible = !wfsLayerPoint.visible
        wfsLayerPolygon.visible = !wfsLayerPoint.visible
      }

      // 删除图层
      function deleteLayer() {
        map.remove(wfsLayerPoint)
        map.remove(wfsLayerLine)
        map.remove(wfsLayerPolygon)
        wfsLayerPoint = null
        wfsLayerLine = null
        wfsLayerPolygon = null
      }
    </script>
  </head>

  <body onload="init();">
    <div id="mapgis-3d-viewer" style="width: 100%; height: 100%"></div>
    <div style="position: absolute; top: 20px; right: 10px; z-index: 10000">
      <span>透明度:</span>
      <input
        id="opacity"
        onmousemove="changeOpacity()"
        type="range"
        min="0"
        max="1"
        step="0.01"
        value="1"
      />
    </div>
    <button
      style="position: absolute; top: 60px; right: 10px; z-index: 10000"
      onclick="changeVisible()"
    >
      显示或隐藏图层
    </button>
    <button
      style="position: absolute; top: 60px; right: 126px; z-index: 10000"
      onclick="deleteLayer()"
    >
      删除图层
    </button>
    <button
      style="position: absolute; top: 60px; right: 203px; z-index: 10000"
      onclick="addWFSLayer()"
    >
      添加图层
    </button>
  </body>
</html>
```
