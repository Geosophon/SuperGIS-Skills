# common/example/layers/featureLayer/igs-feature-layer-grid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/layers/featureLayer/igs-feature-layer-grid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>IGS要素图层 - 网格请求</title>
    <!-- 引入地图引擎库 -->
    <script
      include="engine:cesium"
      src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"
    ></script>
    <!-- 引入token脚本 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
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

      let map,
        view,
        layer,
        layerOpacity = 1
      const { IGSFeatureLayer, WebTileLayer } = zondy.layer
      const { Map, Color, ElevationInfo } = zondy

      const { RandomRenderer } = zondy.renderer
      const {
        SimpleMarkerSymbol,
        SimpleLineSymbol,
        PolygonSymbol3D,
        ColorMaterial,
        ExtrudeSymbol3DLayer
      } = zondy.symbol

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 初始化示例UI
        initUI()
        // 添加瓦片图层
        addIGSTileLayer()
        // 添加要素图层
        addLayer()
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
        if (engineType === 'cesium') {
          // 获取三维场景视图对象
          const viewer = view.getInnerView()
          // 判断是否支持图像渲染像素化处理
          if (Cesium.FeatureDetection.supportsImageRenderingPixelated()) {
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
        // 创建瓦片图层
        const webtileLayer = new WebTileLayer({
          // 加载经纬度的影像地图
          url: 'http://t1.tianditu.com/DataServer?T=img_c&x={col}&y={row}&l={level}',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken(),
          // 图层透明度
          opacity: layerOpacity
        })
        // 添加图层
        map.add(webtileLayer)
      }

      // 添加要素图层
      function addLayer() {
        layer = new IGSFeatureLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/深圳市白模/FeatureServer',
          // 设置最小比例尺
          minScale: 200000,
          // 设置渲染方式
          renderMode: 'grid',
          // 图层透明度
          opacity: layerOpacity,
          // 指定显示一个子图层，仅支持单图层的要素查询，不支持多图层和子图层的要素查询
          sublayerId: '0',
          // 设置渲染样式-统一专题图
          renderer: {
            type: 'simple',
            symbol: new PolygonSymbol3D({
              symbolLayers: [
                // 创建一个三维拉伸区符号突出
                new ExtrudeSymbol3DLayer({
                  // 覆盖物颜色
                  material: new ColorMaterial({
                    color: new Color(255, 255, 255, 1)
                  }),
                  // 拉伸高度
                  size: Math.random() * 100 + 20
                })
              ]
            })
          },
          // 扩展参数
          extensionOptions: {
            debugGrid: true
          }
        })
        // 添加要素图层
        map.add(layer)
        layer.on('layerview-created', (result) => {
          console.log('result: ', result)
          view.goTo({
            layer: result.layer
          })
        })
      }

      // 删除图层
      function deleteLayer() {
        map.remove(layer)
      }

      // 显隐图层
      function toggleLayer() {
        layer.visible = !layer.visible
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          layui.slider.render({
            elem: '#moveStep',
            value: 100,
            min: 0,
            max: 100,
            step: 1,
            theme: 'rgb(21, 134, 238)',
            //自定义提示文本
            setTips: function (value) {
              layerOpacity = value / 100
              return value + '%'
            },
            change: function (value) {
              layer.opacity = layerOpacity
            }
          })
        })
      }
    </script>
  </head>

  <body onload="init();">
    <!--  视图容器div  -->
    <div
      id="mapgis-viewer"
      style="position: absolute; width: 100%; height: 100%"
    ></div>
    <!--  示例UI  -->
    <div class="layui-panel layui-panel-right feature-layer-panel">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label" style="width: 100px"
            >图层透明度</label
          >
          <div class="layui-input-block sample-slider" style="width: 160px">
            <div id="moveStep"></div>
          </div>
        </div>
        <div class="line"></div>
        <div class="layui-form-item">
          <button type="button" class="layui-btn" onclick="addLayer()">
            添加图层
          </button>
          <button
            type="button"
            class="layui-btn"
            onclick="deleteLayer()"
            style="margin-left: 6px"
          >
            删除图层
          </button>
          <button
            type="button"
            class="layui-btn"
            onclick="toggleLayer()"
            style="margin-left: 6px"
          >
            显隐图层
          </button>
        </div>
      </form>
    </div>
  </body>
</html>
```
