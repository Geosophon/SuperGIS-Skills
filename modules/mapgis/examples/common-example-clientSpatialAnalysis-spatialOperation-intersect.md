# common/example/clientSpatialAnalysis/spatialOperation/intersect.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/clientSpatialAnalysis/spatialOperation/intersect.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>求相交几何</title>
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
      const { SimpleFillSymbol, SimpleLineSymbol } = zondy.symbol

      // 相交几何
      const geometry1 = new Polygon({
        coordinates: [
          [
            [113.6, 30.2],
            [114.2, 30.2],
            [114.2, 30.8],
            [113.6, 30.8],
            [113.6, 30.2]
          ],
          [
            [113.8, 30.3],
            [114, 30.3],
            [114, 30.6],
            [113.8, 30.6],
            [113.8, 30.3]
          ]
        ]
      })

      // 相交几何
      let geometry2

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 添加WMTS图层
        addWMTSLayer()
        // 添加标绘图层
        addGraphicsLayer()
        // 初始化server对象
        initServer()
        // 要素查询
        query()
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
      }

      // 初始化server对象
      function initServer() {
        geometryServer = new GeometryServer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/system/GeometryServer'
        });
        featureServer = new FeatureServer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer'
        })
      }

      // 求相交几何
      function intersect() {
        // 清除所有几何
        graphicsLayer.removeAll()
        // 求几何相交部分
        const intersectsGeometry = GeometryEngine.intersect(geometry1, geometry2)
        // 绘制相交部分
        graphicsLayer.add(
          new Feature({
            geometry: intersectsGeometry,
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

      // 要素查询
      function query() {
        // 开始查询
        featureServer.queryFeatures({
          layerId: "0",
          geometry: new Point({
            coordinates: [114, 30.45214]
          })
        }).then(function (result) {
          console.log("查询成功：", result)
          // 清空绘制的要素
          graphicsLayer.removeAll()
          // 设置填充颜色为红色，请开发人员自行设置，这里仅作展示
          const features = result.data.featureSet.features
          for (let i = 0; i < features.length; i++) {
            features[i].symbol = new SimpleFillSymbol({
              color: new Color(51, 136, 255, 0.5),
              outline: new SimpleLineSymbol({
                width: 2,
                color: new Color(153, 204, 255, 1)
              })
            })
          }
          // 绘制要素
          graphicsLayer.addMany(result.data.featureSet)
          // 添加求差的几何
          addPolygon()
          // 设置被求差几何
          geometry2 = features[0].geometry
        })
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
      }

      function addPolygon() {
        graphicsLayer.add(
          new Feature({
            geometry: geometry1,
            symbol: new SimpleFillSymbol({
              color: new Color(154, 255, 154, 0.5),
              outline: new SimpleLineSymbol({
                width: 2,
                color: new Color(154, 255, 154, 1)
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
                <button type="button" class="layui-btn" onclick="intersect()">求相交几何</button>
            </div>
        </form>
    </div>
  </body>
</html>
```
