# common/example/serverSpatialAnalysis/spatialOperation/calculate-topology-relation.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/serverSpatialAnalysis/spatialOperation/calculate-topology-relation.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>拓扑分析</title>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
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
        IGSTileLayer,
        GraphicsLayer
      } = zondy.layer
      const { Map, Color, Feature } = zondy
      const { GeometryServer, FeatureServer } = zondy.service
      const { Polygon, Point, MultiPolygon } = zondy.geometry
      const { SimpleFillSymbol } = zondy.symbol

      // 相交几何
      const differencePolygon2 = new Polygon({
        coordinates: [
          [
            [113.8, 30.4],
            [114.3, 30.4],
            [114.3, 30.8],
            [113.8, 30.8],
            [113.8, 30.4]
          ]
        ]
      })

      // 相交几何
      let differencePolygon1

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 添加瓦片图层
        addIGSTileLayer()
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

      // 拓扑分析
      function topology() {
        geometryServer.calculateTopologyRelation({
          // 相交几何
          geometry1: differencePolygon1,
          // 相交几何
          geometry2: differencePolygon2,
          // 容差，单位和几何坐标系相同
          tolerance: Number(document.getElementById("tolerance").value)
        }).then(function (result) {
          console.log("result:", result)
          document.getElementById("relation").value = result.data.type
        })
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
            features[i].symbol.color = new Color(233, 0, 0)
          }
          // 绘制要素
          graphicsLayer.addMany(result.data.featureSet)
          // 添加求差的几何
          addPolygon()
          // 设置被求差几何
          differencePolygon1 = features[0].geometry
        })
      }

      // 添加瓦片图层
      function addIGSTileLayer() {
        const igsTileLayer = new IGSTileLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Tile/湖北省_4326_normal_3-10/TileServer'
        })
        map.add(igsTileLayer)
        igsTileLayer.on('layerview-created', (result) => {
          view.goTo({
            layer: result.layer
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
            geometry: differencePolygon2,
            symbol: new SimpleFillSymbol({
              color: new Color(0, 1, 255, 0.4)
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
    <div class="layui-panel layui-panel-right" style="width: 335px">
        <form class="layui-form" action="">
            <div class="layui-form-item">
                <div class="layui-form-item">
                    <label class="layui-form-label">容差：</label>
                    <div class="layui-input-block" style="margin-bottom: 6px;width: 180px">
                        <input id="tolerance" value="0.0001" autocomplete="off" class="layui-input">
                    </div>
                </div>
                <div class="layui-form-item">
                    <label class="layui-form-label">拓扑关系：</label>
                    <div class="layui-input-block" style="margin-bottom: 6px;width: 180px">
                        <input id="relation" value="" autocomplete="off" class="layui-input">
                    </div>
                </div>
            </div>
            <div class="layui-form-item" style="float: right;padding-top: 10px">
                <button type="button" class="layui-btn" onclick="topology()">拓扑分析</button>
            </div>
        </form>
    </div>
  </body>
</html>
```
