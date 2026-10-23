# common/example/clientSpatialAnalysis/spatialOperation/simplify.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/clientSpatialAnalysis/spatialOperation/simplify.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>拓扑矫正</title>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
    <!-- 获取天地图token -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css" />
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类

      let map, view, geometryServer, featureServer, graphicsLayer
      const {
        WMTSLayer,
        GraphicsLayer
      } = zondy.layer
      const { Map, Color, Feature } = zondy
      const { GeometryServer, FeatureServer } = zondy.service
      const { Polygon, Point, MultiPolygon, GeometryEngine } = zondy.geometry
      const { SimpleFillSymbol, SimpleLineSymbol, SimpleMarkerSymbol } = zondy.symbol

      // 拓扑校验几何
      let geometry

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 添加WMTS图层
        addWMTSLayer()
        // 添加标绘图层
        addGraphicsLayer()
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
      }

      // 拓扑矫正
      function simplifyFunction() {
        // 拓扑矫正
        const simplifyGeometry = GeometryEngine.simplify(geometry)
        console.log("simplifyGeometry:", simplifyGeometry)
        // 绘制矫正后的几何，校正后以交点处分为两个几何
        graphicsLayer.add(
          new Feature({
            geometry: new Polygon({
              coordinates: simplifyGeometry.coordinates[0]
            }),
            symbol: new SimpleFillSymbol({
              color: new Color(51, 136, 255, 1),
              outline: new SimpleLineSymbol({
                width: 2,
                color: new Color(153, 204, 255, 1)
              })
            })
          })
        )
        graphicsLayer.add(
          new Feature({
            geometry: new Polygon({
              coordinates: simplifyGeometry.coordinates[1]
            }),
            symbol: new SimpleFillSymbol({
              color: new Color(183, 141, 226, 0.5),
              outline: new SimpleLineSymbol({
                width: 2,
                color: new Color(153, 204, 255, 1)
              })
            })
          })
        )
      }

      // 添加WMTS图层
      function addWMTSLayer() {
        const wmtsLayer = new WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/img_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(wmtsLayer)
        // 图层加载完毕
        wmtsLayer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
          view.goTo({
            center: window.center,
            zoom: 7
          })
        })
      }

      // 添加标绘图层
      function addGraphicsLayer() {
        // 创建Graphics图层对象
        graphicsLayer = new GraphicsLayer({
          graphics: []
        })
        // 添加图层对象到地图文档中
        map.add(graphicsLayer)
        // 创建要校验的几何
        geometry = new Polygon({
          coordinates: [
            [
              [114, 30],
              [115, 31],
              [115, 30],
              [114, 31],
              [114, 30]
            ]
          ]
        })

        // 绘制几何
        graphicsLayer.add(
          new Feature({
            geometry: geometry,
            symbol: new SimpleFillSymbol({
              color: new Color(51, 136, 255, 0.5),
              outline: new SimpleLineSymbol({
                width: 2,
                color: new Color(153, 204, 255, 1)
              })
            })
          })
        )
      }
    </script>
  </head>

  <body onload="init();">
    <!--  视图容器div  -->
    <div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
    <!--  示例UI  -->
    <div class="layui-panel layui-panel-right" style="width: auto">
        <form class="layui-form" action="">
            <div class="layui-form-item" style="float: right;padding-top: 10px">
                <button type="button" class="layui-btn" onclick="simplifyFunction()">拓扑矫正</button>
            </div>
        </form>
    </div>
  </body>
</html>
```
