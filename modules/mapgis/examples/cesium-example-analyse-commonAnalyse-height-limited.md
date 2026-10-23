# cesium/example/analyse/commonAnalyse/height-limited.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/analyse/commonAnalyse/height-limited.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>限高分析</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--引入Cesium.js库相关css样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Widgets/widgets.css"/>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/MapGIS/css/mapgis.css"/>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/analyse.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer
      //绘制多边形的工具
      let drawElement = null
      //控高分析
      let heightLimited = null
      //默认限高高度
      let height = 20
      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加一个模型
        addM3DModelCacheLayer()
        //构建一个滑块，方便对高度进行调整
        addSlideBar()
      }

      //初始化三维球体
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

      function addDrawElement() {
        if (drawElement === null) {
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/DrawElement.html
          drawElement = new zondy.cesium.DrawElement(viewer)
        }
        //先移除旧的
        removeHeightLimited()
        //利用DrawElement接口，获取一个矩形的东西南北坐标
        drawElement.startDrawingExtent({
          callback: function (result) {
            //得到绘制矩形接口返回的范围extent，并计算出东南西北点坐标
            let positions = result.extent
            let east = (positions.east * 180) / Math.PI
            let west = (positions.west * 180) / Math.PI
            let north = (positions.north * 180) / Math.PI
            let south = (positions.south * 180) / Math.PI
            //包装得到最终的限高面，成为一个Cartesian3的数组
            let points = []
            points.push(new Cesium.Cartesian3(west, north, 0.0))
            points.push(new Cesium.Cartesian3(west, south, 0.0))
            points.push(new Cesium.Cartesian3(east, south, 0.0))
            points.push(new Cesium.Cartesian3(east, north, 0.0))
            //生成一个控高分析
            heightLimited = addHeightLimited(points, height)
            //利用heightLimited的add接口将分析结果添加上去
            heightLimited.add()
            //停止绘制，解除鼠标行为
            drawElement.stopDrawing()
          }
        })
      }

      //添加一个控高分析实例
      function addHeightLimited(points, height) {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/HeightLimited.html
        return new zondy.cesium.HeightLimited(viewer, {
          height: height, //控高高度
          limitedColor:
            Cesium.Color.fromCssColorString('#ff0000').withAlpha(0.5), //超过高度的颜色
          polygonColor:
            Cesium.Color.fromCssColorString('#ffff00').withAlpha(0.5), //控高面的颜色
          blendTransparency: 0.8, //限高颜色混合比例
          posArray: points //控高面的点集
        })
      }

      //操作面板添加一个拖动条
      function addSlideBar() {
        layui.slider.render({
          elem: '#heightSlide',
          value: height,
          input: true,
          theme: 'rgb(102, 147, 251)',
          change: function (value) {
            height = value
            changeHeightLimitedHeight()
          }
        })
      }

      //变更控高分析的高度
      function changeHeightLimitedHeight() {
        if (heightLimited) {
          heightLimited.height = height
        }
      }

      //清除控高分析
      function removeHeightLimited() {
        if (heightLimited) {
          heightLimited.remove()
          heightLimited = null
        }
      }

      //添加一个模型
      function addM3DModelCacheLayer() {
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D//1.0/ZondyFaceModels/ZondyFaceModels.mcj',
          // 初始化参数
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DLayer)
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <div class="sample-main-panel">
        <div class="slideBarDiv">
          高度控制：
          <div id="heightSlide" class="demo-slider"></div>
        </div>
      </div>
      <div class="sample-button-panel">
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-normal"
          onclick="addDrawElement()"
        >
          添加控高面
        </button>
        <button
          type="button"
          class="layui-btn layui-btn-sm layui-btn-danger"
          onclick="removeHeightLimited()"
        >
          清除
        </button>
      </div>
    </div>
    <style>
      .slideBarDiv {
        margin: 20px 0;
        color: #fff;
      }

      #heightSlide {
        width: 200px;
        display: inline-block;
      }

      .layui-slider {
        top: -2px;
        width: 110px;
        left: 17px;
      }

      .layui-slider-input {
        top: -16px;
        right: -16px;
      }
    </style>
  </body>
</html>
```
