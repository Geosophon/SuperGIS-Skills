# cesium/example/tdGraph/tdGraphBase/td-graph-point.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/tdGraph/tdGraphBase/td-graph-point.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>点</title>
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
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/graphic.css"
    />
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer, graphicsLayer, point
      //取得jquery对象
      let $ = layui.$
      //颜色管理器对象
      let colorpicker = layui.colorpicker

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加天地图
        addTDT()
        //初始化标绘图层
        addGraphicLayer()
        //添加纯色点
        addPoint()
        //视点跳转
        flyTo()
        //初始化示例UI
        initUI()
      }

      //构造三维视图类（视图容器div的id，三维视图设置参数）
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
        //显示鼠标位置
        viewer.showPosition()
      }

      //初始化标绘图层
      function addGraphicLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/GraphicsLayer.html
        graphicsLayer = new zondy.cesium.GraphicsLayer(viewer, {
          clickGraphic: function (graphic) {
            if (!graphic) return
            point = graphic
            //更新样式面板
            $('#point-pixelSize').val(point.style.pixelSize)
            $('#point-outlineWidth').val(point.style.outlineWidth)
            $('#point-offsetHeight').val(point.style.offsetHeight)
            colorpicker.render({
              elem: '#point-color',
              color: point.style.color.toCssHexString(),
              done: function (color) {
                $('#point-color-input').val(color)
                point.style.color = Cesium.Color.fromCssColorString(color)
              }
            })
            colorpicker.render({
              elem: '#point-outline-color',
              color: point.style.outlineColor.toCssHexString(),
              done: function (color) {
                $('#point-outline-color-input').val(color)
                point.style.outlineColor =
                  Cesium.Color.fromCssColorString(color)
              }
            })
            //这个时候展开编辑面板
            $('#editPanel').show()
          },
          getGraphic: function () {
            //每次添加了之后，就关闭绘制
            graphicsLayer.stopDrawing()
          }
        })
      }

      //加载天地图底图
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

      //视点跳转
      function flyTo() {
        //飞到指定视角
        sceneView.goTo({
          center: [114, 30, 10000]
        })
      }

      //添加点
      function addPoint() {
        //纯色点
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/Graphic.html
        let pointGraphic = new zondy.cesium.Graphic({
          //类型
          type: 'point',
          //位置
          positions: [Cesium.Cartesian3.fromDegrees(114, 30, 0)],
          //样式
          style: {
            //填充颜色
            color: Cesium.Color.AQUA,
            //外边框颜色
            outlineColor: Cesium.Color.WHITE,
            //外边框宽度
            outlineWidth: 4,
            //半径
            pixelSize: 40,
            //离地高度
            offsetHeight: 400
          }
        })
        //将标绘点加入标绘图层
        graphicsLayer.addGraphic(pointGraphic)
      }

      //初始化示例UI
      function initUI() {
        //示例UI相关
        layui.use('colorpicker', function () {
          //半径
          $('#point-pixelSize').bind('input propertychange', function () {
            point.style.pixelSize = clampNumberValue(
              $('#point-pixelSize').val()
            )
          })
          //外边框宽度
          $('#point-outlineWidth').bind('input propertychange', function () {
            point.style.outlineWidth = clampNumberValue(
              $('#point-outlineWidth').val()
            )
          })
          //离地高度
          $('#point-offsetHeight').bind('input propertychange', function () {
            point.style.offsetHeight = clampNumberValue(
              $('#point-offsetHeight').val()
            )
          })
          //填充颜色
          colorpicker.render({
            elem: '#point-color',
            color: '#9dfafe',
            done: function (color) {
              $('#point-color-input').val(color)
              point.style.color = Cesium.Color.fromCssColorString(color)
            }
          })
          //外边框颜色
          colorpicker.render({
            elem: '#point-outline-color',
            color: '#ffffff',
            done: function (color) {
              $('#point-outline-color-input').val(color)
              point.style.outlineColor = Cesium.Color.fromCssColorString(color)
            }
          })
        })
      }

      function startDrawing() {
        //将编辑面板关闭掉
        $('#editPanel').hide()
        graphicsLayer.startDrawing({
          type: 'point',
          style: {
            color: Cesium.Color.fromCssColorString(
              $('#point-color-input').val()
            ),
            outlineColor: Cesium.Color.fromCssColorString(
              $('#point-outline-color-input').val()
            ),
            outlineWidth: clampNumberValue($('#point-outlineWidth').val(), [0]),
            pixelSize: clampNumberValue($('#point-pixelSize').val(), [0]),
            offsetHeight: clampNumberValue($('#point-offsetHeight').val())
          }
        })
      }

      //删除标绘
      function deleteLabel() {
        point.remove()
        $('#editPanel').hide()
      }

      // 获取合法的number数据输入
      function clampNumberValue(inputValue, limits) {
        let max, min
        if (Array.isArray(limits) && limits.length > 0) {
          if (limits.length === 1) {
            min = limits[0]
          } else {
            max = limits[1]
          }
        }
        let value = Number(inputValue)
        if (Number.isNaN(value)) {
          if (typeof min === 'number') {
            return min
          } else {
            return 0
          }
        }
        if (typeof min === 'number' && value <= min) {
          return min
        }
        if (typeof max === 'number' && value >= max) {
          return max
        }
        return value
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div
      class="layui-panel layui-panel-right"
      style="text-align: center; width: 140px; padding: 10px"
    >
      <button
        onclick="startDrawing()"
        style="margin: 0 auto !important"
        type="button"
        class="layui-btn layui-btn-normal graphic-button-margin"
      >
        添加点
      </button>
    </div>
    <div class="layui-panel layui-panel-right" id="editPanel">
      <form class="layui-form" action="" lay-filter="example">
        <div class="sample-main-panel">
          <div class="layui-form-item">
            <label class="layui-form-label">填充颜色</label>
            <div
              class="layui-input-inline"
              style="width: 145px; margin-left: 10px"
            >
              <input
                disabled
                type="text"
                value="#00ffff"
                placeholder="填充颜色"
                class="layui-input"
                id="point-color-input"
              />
            </div>
            <div class="layui-inline">
              <div id="point-color"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">外边框颜色</label>
            <div
              class="layui-input-inline"
              style="width: 145px; margin-left: 10px"
            >
              <input
                disabled
                type="text"
                value="#ffffff"
                placeholder="外边框颜色"
                class="layui-input"
                id="point-outline-color-input"
              />
            </div>
            <div class="layui-inline">
              <div id="point-outline-color"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">半径</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="point-pixelSize"
                value="40"
                type="text"
                name="title"
                lay-verify="title"
                autocomplete="off"
                placeholder="40"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">外边框宽度</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="point-outlineWidth"
                value="4"
                type="text"
                name="title"
                lay-verify="title"
                autocomplete="off"
                placeholder="4"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">离地高度</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="point-offsetHeight"
                type="text"
                value="100"
                name="title"
                lay-verify="title"
                autocomplete="off"
                placeholder="100"
                class="layui-input"
              />
            </div>
          </div>
        </div>
        <div class="sample-button-panel">
          <button
            onclick="$('#editPanel').hide()"
            style="float: right; width: auto; margin-right: 0 !important"
            type="button"
            class="layui-btn layui-btn-normal graphic-button-margin"
          >
            关闭面板
          </button>
          <span
            onclick="deleteLabel()"
            style="
              cursor: pointer;
              float: right;
              line-height: 32px;
              margin-right: 15px;
            "
            >删除标绘</span
          >
        </div>
      </form>
    </div>
  </body>
</html>
```
