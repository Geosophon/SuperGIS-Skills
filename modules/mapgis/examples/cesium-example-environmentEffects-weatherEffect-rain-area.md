# cesium/example/environmentEffects/weatherEffect/rain-area.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/environmentEffects/weatherEffect/rain-area.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>积雨特效</title>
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
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer
      //绘制多边形的工具
      let drawElement = null
      //绘制区域
      let primitives = null

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加天地图
        addTDT()
        //添加中地大楼模型
        addZondyBuilding()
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

      //添加天地图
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

      //加载中地大楼
      function addZondyBuilding() {
        let url =
          'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D//1.0/ZondyFaceModels/ZondyFaceModels.mcj'
        let M3DLayer = new zondy.layer.M3DModelCacheLayer({
          url: url,
          // 初始化参数
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DLayer)
      }

      //绘制积雨区域
      function rainArea() {
        //启用场景的光源
        viewer.scene.globe.enableLighting = true
        // 设置太阳时间
        var utc = Cesium.JulianDate.fromDate(new Date('2021/05/04 12:00:00')) //UTC
        viewer.clockViewModel.currentTime = Cesium.JulianDate.addHours(
          utc,
          8,
          new Cesium.JulianDate()
        ) //北京时间=UTC+8=GMT+8
        // 绘制前先清除之前的效果
        clearRainArea()
        //绘制工具
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/DrawElement.html
        drawElement = new zondy.cesium.DrawElement(viewer)
        drawElement.startDrawingPolygon({
          //绘制过程中区域的颜色
          color: new Cesium.Color(0.5, 0.8, 0.3),
          //绘制完成后的回调
          callback: function (result) {
            //覆盖地形显示
            var polygon = new Cesium.GroundPrimitive({
              //要渲染的几何实例
              geometryInstances: new Cesium.GeometryInstance({
                geometry: new Cesium.PolygonGeometry({
                  //根据绘制的点集合，生成可包含孔的多边形层次结构
                  polygonHierarchy: new Cesium.PolygonHierarchy(
                    result.positions
                  ),
                  vertexFormat: Cesium.EllipsoidSurfaceAppearance.VERTEX_FORMAT
                })
              }),
              //渲染外观
              appearance: new Cesium.EllipsoidSurfaceAppearance({
                //材质
                material: new Cesium.Material({
                  fabric: {
                    //材质类型
                    type: 'Water',
                    uniforms: {
                      //水的底色
                      baseWaterColor: new Cesium.Color(0.2, 0.3, 0.6, 0.7)
                    }
                  }
                })
              }),
              //3D瓦片
              classificationType: Cesium.ClassificationType.CESIUM_3D_TILE
            })
            //效果添加到场景
            primitives = viewer.scene.primitives.add(polygon)
            //绘制完清除工具
            if (drawElement) {
              drawElement.stopDrawing()
            }
          }
        })
      }

      //清除分析结果
      function clearRainArea() {
        if (primitives) {
          viewer.scene.primitives.remove(primitives)
          primitives = null
        }
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right" style="width: auto">
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-normal"
        onclick="rainArea()"
      >
        绘制积雨区域
      </button>
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-danger"
        onclick="clearRainArea()"
      >
        移除积雨区域
      </button>
    </div>
  </body>
</html>
```
