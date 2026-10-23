# cesium/example/analyse/turfAnalyse/along.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/analyse/turfAnalyse/along.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>插值</title>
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
      //起点
      let startPoint = [89.341, 30.92]
      //终点
      let endPoint = [133.989, 30.92]
      //路线对象
      let originData = {
        //类型
        type: 'FeatureCollection',
        //要素
        features: [
          {
            //要素类型
            type: 'Feature',
            //要素几何结构
            geometry: {
              //几何类型
              type: 'LineString',
              //坐标数组
              coordinates: [startPoint, endPoint]
            }
          }
        ]
      }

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
          center: [114.289398, 30.59418345, 5000000.0]
        })
      }

      //加载基础数据效果
      function loadOriginData() {
        //添加简单线显示
        viewer.dataSources.add(
          Cesium.GeoJsonDataSource.load(originData, {
            //线颜色
            stroke: Cesium.Color.SKYBLUE.withAlpha(0.7),
            //填充色
            fill: Cesium.Color.SKYBLUE.withAlpha(0.7),
            //线宽
            strokeWidth: 5
          })
        )
      }

      //插值分析
      function along() {
        //计算距离，传入起点和终点
        let lineDistance = turf.distance(startPoint, endPoint, {
          //单位，千米
          units: 'kilometers'
        })
        //完成插值的点数组
        let arc = []
        //插入点数量
        let count = 100
        //将线长度均分
        let clip = lineDistance / count
        //将均分线插值
        for (let i = 0; i < lineDistance; i += clip) {
          //计算对应第i个插值点的位置
          let segment = turf.along(
            //原始线段，至少要有 2 个点
            originData.features[0],
            //距离起点的插入距离
            i,
            {
              //单位，千米
              units: 'kilometers'
            }
          )
          //将插值点加入到原始数据中
          arc.push(segment.geometry.coordinates)
        }
        //添加终点
        arc.push(endPoint)
        //更新数据
        originData.features[0].geometry.coordinates = arc
        //添加分析结果
        loadAnalyseData()
      }

      //添加分析结果
      function loadAnalyseData() {
        let dataSource = viewer.dataSources.add(
          Cesium.GeoJsonDataSource.load(originData, {
            //线颜色
            stroke: Cesium.Color.RED,
            //填充色
            fill: Cesium.Color.RED,
            //线宽
            strokeWidth: 5
          })
        )
        //视角飞行
        viewer.flyTo(dataSource)
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 116px">
      <form class="layui-form" action="">
        <div class="sample-button-panel">
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="along()"
          >
            线插值分析
          </button>
        </div>
      </form>
    </div>
  </body>
</html>
```
