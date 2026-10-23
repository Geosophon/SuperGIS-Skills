# cesium/example/tdGraph/tdGraphBase/td-graph-marker.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/tdGraph/tdGraphBase/td-graph-marker.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>标注+广告牌</title>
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
      let map, sceneView, viewer, graphicsLayer, marker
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
        //添加marker
        addMarker()
        //视点跳转
        flyT0()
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
      }

      //初始化标绘图层
      function addGraphicLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/GraphicsLayer.html
        graphicsLayer = new zondy.cesium.GraphicsLayer(viewer, {
          clickGraphic: function (graphic) {
            if (!graphic) return
            marker = graphic
            //更新样式面板
            let formParam = {
              labelPlaceType: marker.style.labelPlaceType,
              labelPadding: marker.style.labelPadding,
              font: marker.style.font,
              text: marker.style.text,
              fillColor: marker.style.fillColor.toCssHexString(),
              image: marker.style.image,
              offsetHeight: marker.style.offsetHeight
            }
            layui.form.val('example', formParam)
            //颜色
            colorpicker.render({
              elem: '#marker-fillColor',
              color: marker.style.fillColor.toCssHexString(),
              done: function (color) {
                $('#marker-fillColor-input').val(color)
                marker.style.fillColor = Cesium.Color.fromCssColorString(color)
              }
            })
            //这个时候展开编辑面板
            $('#editPanel').show()
          },
          getGraphic: function () {
            //绘制完停止绘制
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
      function flyT0() {
        //飞到指定视角
        sceneView.goTo({
          center: [114, 30, 10000]
        })
      }

      //添加marker
      function addMarker() {
        //纯色marker
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/Graphic.html
        let markerGraphic = new zondy.cesium.Graphic({
          //类型
          type: 'marker',
          //位置
          positions: [Cesium.Cartesian3.fromDegrees(114, 30, 0)],
          //样式
          style: {
            // 文字样式
            labelStyle: {
              //文字相对于图片方位
              labelPlaceType: 'topCenter',
              //文字相对于图片间距
              labelPadding: 20,
              //字体
              font: '30px sans-serif',
              //文字内容
              text: '这是Marker',
              //文字颜色
              fillColor: Cesium.Color.RED
            },
            // billboard样式
            billboardStyle: {
              //billboard图片链接
              image: 'http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/image/icon.png',
            },
            //离地高度
            offsetHeight: 100
          }
        })
        //将标绘点加入标绘图层
        graphicsLayer.addGraphic(markerGraphic)
      }

      //初始化示例UI
      function initUI() {
        //示例UI相关
        layui.use('colorpicker', function () {
          //文字相对于图片方位
          layui.form.on('select(labelPlaceType)', function (data) {
            marker.style.labelPlaceType = $('#marker-labelPlaceType').val()
          })

          //文字相对于图片间距
          $('#marker-labelPadding').bind('input propertychange', function () {
            marker.style.labelPadding = clampNumberValue(
              $('#marker-labelPadding').val(),
              [0]
            )
          })

          //字体
          $('#marker-font').bind('input propertychange', function () {
            marker.style.font = checkFont($('#marker-font').val())
          })

          //文字内容
          $('#marker-text').bind('input propertychange', function () {
            marker.style.text = $('#marker-text').val()
          })

          //文字颜色
          colorpicker.render({
            elem: '#marker-fillColor',
            color: '#ff0000',
            done: function (color) {
              $('#marker-fillColor-input').val(color)
              marker.style.fillColor = Cesium.Color.fromCssColorString(color)
            }
          })
          $('#marker-fillColor-input').val('#ff0000')

          //图片
          layui.form.on('select(image)', function (data) {
            marker.style.image = $('#marker-image').val()
          })

          //离地高度
          $('#marker-offsetHeight').bind('input propertychange', function () {
            marker.style.offsetHeight = clampNumberValue(
              $('#marker-offsetHeight').val()
            )
          })
        })
      }

      function startDrawing() {
        // 展示面板
        $('#editPanel').hide()
        graphicsLayer.startDrawing({
          type: 'marker',
          style: {
            // 文字样式
            labelStyle: {
              //文字相对于图片方位
              labelPlaceType: 'topCenter',
              //文字相对于图片间距
              labelPadding: 20,
              //字体
              font: '30px sans-serif',
              //文字内容
              text: '这是Marker',
              //文字颜色
              fillColor: Cesium.Color.RED
            },
            // billboard样式
            billboardStyle: {
              //billboard图片链接
              image: 'http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/image/icon.png',
            },
            //离地高度
            offsetHeight: 100
          }
        })
      }

      //验证字体，如果不符合规范，那么设置成默认字体，否则会报错
      function checkFont(font) {
        let fontArr = font.trim().split(' ')
        if (fontArr && fontArr.length === 2) {
          let size = fontArr[0]
          let family = fontArr[1]
          let sizeN = parseInt(size)
          if (sizeN > 0) {
            // 拼接成类似'30px sans-serif'格式
            return `${sizeN}px ${family}`
          }
        }
        return '30px sans-serif'
      }

      //删除标绘
      function deleteLabel() {
        marker.remove()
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
        style="margin: 0 auto !important; width: auto"
        type="button"
        class="layui-btn layui-btn-normal graphic-button-margin"
      >
        添加marker
      </button>
    </div>
    <div
      class="layui-panel layui-panel-right"
      id="editPanel"
      style="display: none; top: 70px"
    >
      <form class="layui-form" action="" lay-filter="example">
        <div class="sample-main-panel">
          <div class="layui-form-item">
            <label class="layui-form-label">文字相对于图片方位</label>
            <div class="layui-input-block" style="width: 183px">
              <select
                id="marker-labelPlaceType"
                name="labelPlaceType"
                lay-filter="labelPlaceType"
              >
                <option value="topCenter">靠上居中</option>
                <option value="rightCenter">右边居中</option>
                <option value="bottomCenter">底部居中</option>
                <option value="leftCenter">左边居中</option>
              </select>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">文字相对于图片间距</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="marker-labelPadding"
                value="20"
                type="text"
                name="title"
                autocomplete="off"
                placeholder="4"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">字体</label>
            <div class="layui-input-block">
              <input
                id="marker-font"
                value="30px sans-serif"
                type="text"
                name="font"
                autocomplete="off"
                placeholder="30px sans-serif"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">文字内容</label>
            <div class="layui-input-block">
              <input
                id="marker-text"
                value="这是Marker"
                type="text"
                name="text"
                autocomplete="off"
                placeholder="这是Marker"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">文字颜色</label>
            <div
              class="layui-input-inline"
              style="width: 145px; margin-left: 10px"
            >
              <input
                disabled
                type="text"
                placeholder="文字颜色"
                class="layui-input"
                name="fillColor"
                id="marker-fillColor-input"
              />
            </div>
            <div class="layui-inline">
              <div id="marker-fillColor"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">图片</label>
            <div class="layui-input-block" style="width: 183px">
              <select id="marker-image" name="image" lay-filter="image">
                <option
                  value="http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/image/icon.png"
                >
                  icon1
                </option>
                <option
                  value="http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/image/icon2.png"
                >
                  icon2
                </option>
              </select>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">离地高度</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="marker-offsetHeight"
                type="text"
                value="100"
                name="title"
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
