# common/example/baseObject/geometry/circle.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/baseObject/geometry/circle.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>圆几何</title>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"
    />
    <!--示例公共样式-->
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"
    />
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类

      let map, view, graphicsLayer, circle, feature
      const { IGSTileLayer, GraphicsLayer } = zondy.layer
      const { Map, Feature, Color } = zondy
      const { Circle } = zondy.geometry
      const { SimpleFillSymbol, SimpleLineSymbol } = zondy.symbol
      let $ = layui.jquery

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 添加瓦片图层
        addIGSTileLayer()
        // 添加几何图层
        addGraphicsLayer()
        // 创建几何要素
        circle = newCircle()
        // 添加几何要素
        addFeature(circle)
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
        // 获取地图引擎类型
        const engineType = localStorage.getItem('engine-type', 'cesium')
        // 针对三维进行特殊处理
        if (engineType === 'cesium'){
          // 获取三维场景视图对象
          const viewer = view.getInnerView()
          // 判断是否支持图像渲染像素化处理
          if(Cesium.FeatureDetection.supportsImageRenderingPixelated()){
            // 使得该值和浏览器保持一致，文字或者图形的渲染结果会更加平滑
            viewer.resolutionScale = window.devicePixelRatio
          }
          // 开启抗锯齿，文字或者图形的渲染结果会更加平滑
          viewer.scene.fxaa = true
          viewer.scene.postProcessStages.fxaa.enabled = true
        }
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
          getViewParams()
        })
      }

      // 添加几何图层
      function addGraphicsLayer() {
        // 创建Graphics图层对象
        graphicsLayer = new GraphicsLayer({
          graphics: []
        })
        // 添加图层对象到地图文档中
        map.add(graphicsLayer)
      }

      // 创建几何要素
      function newCircle() {
        return new Circle({
          // 设置圆的中心点
          center: [113.2, 30.5],
          // 设置圆的半径，单位米
          radius: 100000,
          // 设置圆转多边形时分割点的数量
          numberOfPoints: 200
        })
      }

      // 添加几何要素
      function addFeature(circle) {
        if (feature) {
          graphicsLayer.remove(feature)
          feature = undefined
        }
        // 创建区几何要素
        feature = new Feature({
          // 创建区几何
          geometry: circle,
          // 设置符号样式
          symbol: new SimpleFillSymbol({
            // 设置填充颜色
            color: new Color(0, 255, 0, 1),
            // 设置外边线样式
            outline: new SimpleLineSymbol({
              // 设置外边线颜色
              color: new Color(255, 0, 0, 1),
              // 设置外边线宽度，单位像素
              width: 2
            })
          })
        })
        graphicsLayer.add(feature)
      }

      // 自动获取当前几何点位置
      function getViewParams() {
        $('#circle-center-lon-input').val(circle.center[0])
        $('#circle-center-lat-input').val(circle.center[1])
        $('#circle-radius-input').val(circle.radius)
      }

      // 修改几何坐标
      function setCircleCoord() {
        let center = [
          Number($('#circle-center-lon-input').val()),
          Number($('#circle-center-lat-input').val())
        ]
        let radius = Number($('#circle-radius-input').val())
        circle = new Circle({
          center: center,
          radius: radius
        })
        // 将修改坐标后的几何要素添加到图层中
        addFeature(circle)
        $('#circle-center-lon-input').val(circle.center[0])
        $('#circle-center-lat-input').val(circle.center[1])
        $('#circle-radius-input').val(circle.radius)
      }
    </script>
  </head>

  <body onload="init();">
    <!--  视图容器div  -->
    <div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label">圆心经度:</label>
          <div class="layui-input-block" style="margin-bottom: 6px">
            <input
              id="circle-center-lon-input"
              value="0"
              autocomplete="off"
              class="layui-input"
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label">圆心纬度:</label>
          <div class="layui-input-block" style="margin-bottom: 6px">
            <input
              id="circle-center-lat-input"
              value="0"
              autocomplete="off"
              class="layui-input"
            />
          </div>
        </div>
        <div class="layui-form-item">
          <label class="layui-form-label" style="width: 89px;">圆心半径(米):</label>
          <div class="layui-input-block" style="margin-bottom: 6px">
            <input
              id="circle-radius-input"
              value="0"
              autocomplete="off"
              class="layui-input"
            />
          </div>
        </div>
        <div class="layui-form-item">
          <button
            type="button"
            class="layui-btn"
            style="float: right; width: auto"
            onclick="setCircleCoord()"
          >
            修改坐标
          </button>
        </div>
      </form>
    </div>
  </body>
</html>
```
