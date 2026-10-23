# cesium/example/analyse/turfAnalyse/topology.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/analyse/turfAnalyse/topology.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>求交判断</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--turf.js库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/turf/turf.min.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
   <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/analyse.css"/>
    <script>
      'use strict'
      let map, sceneView, viewer
      let dataSource
      //GeoJson1
      let poly1
      //GeoJson2
      let poly2
      //求交判断geoJson
      let geoJson
      //原始数据多边形1
      let originData1 = [
        [-122.801742, 45.48565],
        [-122.801742, 45.60491],
        [-122.584762, 45.60491],
        [-122.584762, 45.48565],
        [-122.801742, 45.48565]
      ]
      //多边形2
      let originData2 = [
        [-122.520217, 45.535693],
        [-122.64038, 45.553967],
        [-122.720031, 45.526554],
        [-122.669906, 45.507309],
        [-122.723464, 45.446643],
        [-122.532577, 45.408574],
        [-122.487258, 45.477466],
        [-122.520217, 45.535693]
      ]

      //初始化
      function init() {
        // 地图初始化
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //加载天地图
        addTDT()
        //飞到指定视角
        flyTo()
        //加载原始的点数据
        loadOriginData()
      }

      //初始化球体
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
      }

      //加载天地图
      function addTDT() {
        let TDTLayer = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/img_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(TDTLayer)
      }

      //设置相机位置
      function flyTo() {
        //飞到指定视角
        sceneView.goTo({
          center: [-122.701742, 45.48565, 100000.0]
        })
      }

      //加载基础数据效果
      function loadOriginData() {
        //显示多边形
        poly1 = addOriginSource(originData1, Cesium.Color.RED.withAlpha(0.5))
        poly2 = addOriginSource(originData2, Cesium.Color.BLUE.withAlpha(0.5))
      }

      // 加载多边形
      function addOriginSource(originData, color) {
        //坐标数组换成GeoJson
        let poly = turf.polygon([originData])
        //添加显示
        let originDataSource = viewer.dataSources.add(
          Cesium.GeoJsonDataSource.load(poly, {
            //填充色
            fill: color,
            //线宽
            strokeWidth: 5
          })
        )
        return poly
      }

      //点击求交判断分析
      function intersect() {
        intersectSource().then((res) => {
          //保存结果资源，移除时使用
          dataSource = res
        })
      }

      //求交判断分析
      function intersectSource() {
        //先移除之前的分析结果
        if (dataSource) {
          viewer.dataSources.remove(dataSource)
        }
        //求交判断函数
        geoJson = turf.intersect(poly1, poly2)
        //显示求交判断分析结果
        let source = viewer.dataSources.add(
          Cesium.GeoJsonDataSource.load(geoJson, {
            //填充色
            fill: Cesium.Color.fromBytes(255, 255, 255, 210),
            //线宽
            strokeWidth: 5
          })
        )
        return source
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 130px">
      <form class="layui-form" action="">
        <div class="sample-button-panel">
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="intersect()"
          >
            求交判断分析
          </button>
        </div>
      </form>
    </div>
  </body>
</html>
```
