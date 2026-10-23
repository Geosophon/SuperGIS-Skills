# cesium/example/analyse/turfAnalyse/centroid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/analyse/turfAnalyse/centroid.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>中心点</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--turf.js库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/turf/turf.min.js"></script>
    <!--geohash.js库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/geohash/geohash.js"></script>
    <!--geojson.js库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/geojson/geojson.min.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
   <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/analyse.css"/>
    <script>
      'use strict'
      let map, sceneView, viewer
      //geoJson数据
      let points
      //原始数据
      let originData = {
        took: 285,
        timed_out: false,
        _shards: { total: 5, successful: 5, failed: 0 },
        hits: { total: 16189203, max_score: 0.0, hits: [] },
        aggregations: {
          geohash: {
            buckets: [
              { key: 'wx4g', doc_count: 5865362 },
              { key: 'wx4e', doc_count: 4889426 },
              { key: 'wx4d', doc_count: 2834451 },
              { key: 'wx4f', doc_count: 2075264 },
              { key: 'wx4u', doc_count: 174002 },
              { key: 'wx49', doc_count: 121119 },
              { key: 'wx4s', doc_count: 106625 },
              { key: 'wx4c', doc_count: 45276 },
              { key: 'wx43', doc_count: 42310 },
              { key: 'wx55', doc_count: 10678 },
              { key: 'wx5h', doc_count: 8540 },
              { key: 'wx54', doc_count: 7740 },
              { key: 'wx46', doc_count: 4249 },
              { key: 'wx5k', doc_count: 3163 },
              { key: 'wx51', doc_count: 681 },
              { key: 'wx47', doc_count: 317 }
            ]
          }
        }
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
          center: [114.289398, 30.59418345, 500000.0]
        })
      }

      //准备数据
      function loadOriginData() {
        let columnarPoints = []
        originData.aggregations.geohash.buckets.forEach(function (bucket) {
          //解析geoHash，得到多个数据
          let coordinates = decodeGeoHash(bucket.key)
          //数值
          let countNumber = bucket.doc_count
          //中心点
          let point = {
            pointKey: [
              //[0] min [1]max [2] 中心点
              coordinates.longitude[2],
              coordinates.latitude[2]
            ],
            count: countNumber
          }
          columnarPoints.push(point)
        })
        //解析成geoJson数据
        points = GeoJSON.parse(columnarPoints, {
          Point: 'pointKey'
        })
        //添加所有的点
        let originDataSource = viewer.dataSources.add(
          Cesium.GeoJsonDataSource.load(points, {
            //marker大小
            markerSize: 50,
            //marker颜色
            markerColor: Cesium.Color.SKYBLUE.withAlpha(0.7)
          })
        )
        //视角飞行
        viewer.flyTo(originDataSource)
      }

      //中心点分析
      function centroid() {
        //turf.centroid分析
        let geoJson = turf.centroid(points)
        //添加分析结果
        viewer.dataSources.add(
          Cesium.GeoJsonDataSource.load(geoJson, {
            //marker大小
            markerSize: 50,
            //marker颜色
            markerColor: Cesium.Color.RED.withAlpha(0.7)
          })
        )
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: 118px">
      <form class="layui-form" action="">
        <div class="sample-button-panel">
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="centroid()"
          >
            中心点分析
          </button>
        </div>
      </form>
    </div>
  </body>
</html>
```
