# cesium/example/tdGraph/tdGraphBase/td-graph-square.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/tdGraph/tdGraphBase/td-graph-square.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>正方形</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--html2canvas库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/html2canvas/html2canvas.min.js"></script>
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
      let map, sceneView, viewer, graphicsLayer, square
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
        //初始化标绘图层
        addGraphicLayer()
        //图片材质正方形
        addImageSquare()
        //html材质
        addHtmlSquare()
        //纯色正方形
        addColorSquare()
        //正方体
        addSquareVolume()
        //加载天地图底图
        addTDT()
        //视点跳转
        flyTo()
        //初始化示例UI
        initUI()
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
        //显示鼠标位置
        viewer.showPosition()
      }

      //添加标绘图层
      function addGraphicLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/GraphicsLayer.html
        graphicsLayer = new zondy.cesium.GraphicsLayer(viewer, {
          clickGraphic: function (graphic) {
            square = graphic
            //将各类文本框隐藏
            $('#square-image').parents('.layui-form-item').hide()
            $('#square-repeatX').parents('.layui-form-item').hide()
            $('#square-repeatY').parents('.layui-form-item').hide()
            $('#square-extrudedHeight').parents('.layui-form-item').hide()
            $('#square-color-input').parents('.layui-form-item').hide()
            //更新样式面板
            $('#square-height').val(square.style.height)
            //材质类型
            let material = square.style.material
            if (typeof material === 'undefined') {
              colorpicker.render({
                elem: '#square-color',
                color: square.style.color.toCssHexString(),
                done: function (color) {
                  $('#square-color-input').val(color)
                  square.style.color = Cesium.Color.fromCssColorString(color)
                }
              })
              $('#square-color-input').parents('.layui-form-item').show()
              $('#square-extrudedHeight').val(
                square.style.extrudedHeight ? square.style.extrudedHeight : 0
              )
              $('#square-extrudedHeight').parents('.layui-form-item').show()
            } else {
              $('#square-image').val(square.style.material.uniforms.image)
              $('#square-repeatX').val(square.style.material.uniforms.repeat.x)
              $('#square-repeatY').val(square.style.material.uniforms.repeat.y)
              $('#square-image').parents('.layui-form-item').show()
              $('#square-repeatX').parents('.layui-form-item').show()
              $('#square-repeatY').parents('.layui-form-item').show()
            }
            //这个时候展开编辑面板
            $('#editPanel').show()
          },
          getGraphic: function () {
            graphicsLayer.stopDrawing()
          }
        })
      }

      //图片材质正方形
      function addImageSquare() {
        let squareGraphic = new zondy.cesium.Graphic({
          //类型
          type: 'square',
          //几何点坐标
          positions: [
            new Cesium.Cartesian3(
              -2246131.3103201385,
              5052436.7229545135,
              3169060.6153778373
            ),
            new Cesium.Cartesian3(
              -2249857.227111552,
              5052643.272345475,
              3166102.274668393
            )
          ],
          //样式
          style: {
            // 材图片材质
            // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium/Material.html
            material: Cesium.Material.fromType(Cesium.Material.ImageType, {
              //图片url
              image:
                'http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/image/earth.jpg',
              // x、y轴重复
              repeat: new Cesium.Cartesian2(1.0, 1.0)
            }),
            // 离地高度
            height: 100
          }
        })
        //将标绘点添加入标绘图层
        graphicsLayer.addGraphic(squareGraphic)
      }

      //html材质
      function addHtmlSquare() {
        //先将html可见
        document.getElementById('htmlGraph').style.display = 'block'
        //再利用html2canvas转换成图片
        html2canvas(document.getElementById('htmlGraph'), {
          //canvas宽度
          width: 200,
          //canvas高度
          height: 200,
          //canvas分辨率，越大越清晰
          scale: 2
        }).then(function (canvas) {
          //在这里可以拿到base64编码的图片
          let dataUrl = canvas.toDataURL('image/png', 1.0)
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/Graphic.html
          let squareGraphic = new zondy.cesium.Graphic({
            //类型
            type: 'square',
            //几何点坐标
            positions: [
              new Cesium.Cartesian3(
                -2250131.3103201385,
                5050436.7229545135,
                3169060.6153778373
              ),
              new Cesium.Cartesian3(
                -2253857.227111552,
                5050643.272345475,
                3166102.274668393
              )
            ],
            //样式
            style: {
              // 材图片材质
              // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium/Material.html
              material: Cesium.Material.fromType(Cesium.Material.ImageType, {
                //图片url
                image: dataUrl,
                // x、y轴重复
                repeat: new Cesium.Cartesian2(1.0, 1.0)
              }),
              // 离地高度
              height: 100
            }
          })
          //将标绘点添加入标绘图层
          graphicsLayer.addGraphic(squareGraphic)
        })
      }

      //纯色正方形
      function addColorSquare() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/Graphic.html
        let squareGraphic2 = new zondy.cesium.Graphic({
          //类型
          type: 'square',
          //几何点数组
          positions: [
            new Cesium.Cartesian3(
              -2254079.226838635,
              5048756.293670064,
              3168933.429709919
            ),
            new Cesium.Cartesian3(
              -2257757.265366248,
              5048921.9629604705,
              3166069.1485828133
            )
          ],
          //样式
          style: {
            // 颜色
            color: Cesium.Color.SALMON,
            // 离地高度
            height: 100
          }
        })
        //将标绘点添加入标绘图层
        graphicsLayer.addGraphic(squareGraphic2)
      }

      //正方体
      function addSquareVolume() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/cesium/api/cesium-mapgis/Graphic.html
        let squareGraphic4 = new zondy.cesium.Graphic({
          //类型
          type: 'square',
          //几何点数组
          positions: [
            new Cesium.Cartesian3(
              -2251172.816461849,
              5052634.917592609,
              3164841.938442803
            ),
            new Cesium.Cartesian3(
              -2254726.6446384955,
              5052864.265399153,
              3161964.004876993
            )
          ],
          // 样式
          style: {
            // 颜色
            color: Cesium.Color.SPRINGGREEN,
            // 离地高度
            height: 100,
            // 拉伸高度
            extrudedHeight: 600
          }
        })
        //将标绘添加入标绘图层
        graphicsLayer.addGraphic(squareGraphic4)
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

      //初始化示例UI
      function initUI() {
        layui.use('colorpicker', function () {
          //离地高度
          $('#square-height').bind('input propertychange', function () {
            square.style.height = clampNumberValue($('#square-height').val())
          })

          $('#square-image').bind('input propertychange', function () {
            square.style.material.uniforms.image = $('#square-image').val()
          })

          $('#square-extrudedHeight').bind('input propertychange', function () {
            square.style.extrudedHeight = clampNumberValue(
              $('#square-extrudedHeight').val(),
              [0]
            )
          })
          $('#square-repeatX').bind('input propertychange', function () {
            square.style.material.uniforms.repeat.x = clampNumberValue(
              $('#square-repeatX').val(),
              [0]
            )
          })
          $('#square-repeatY').bind('input propertychange', function () {
            square.style.material.uniforms.repeat.y = clampNumberValue(
              $('#square-repeatY').val(),
              [0]
            )
          })
        })
      }

      //视点跳转
      function flyTo() {
        //飞到指定视角
        sceneView.goTo({
          center: [114.0791, 29.9492, 29000]
        })
      }

      function startDrawing() {
        $('#editPanel').hide()
        graphicsLayer.startDrawing({
          type: 'square',
          style: {
            color: Cesium.Color.fromCssColorString(
              $('#square-color-input').val()
            ),
            height: clampNumberValue($('#square-height').val(), [0])
          }
        })
      }

      function deleteSquare() {
        square.remove()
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
        style="width: auto; margin: 0 auto !important"
        type="button"
        class="layui-btn layui-btn-normal graphic-button-margin"
      >
        添加正方形
      </button>
    </div>
    <div
      class="layui-panel layui-panel-right"
      id="editPanel"
      style="display: none; top: 70px"
    >
      <form class="layui-form" action="">
        <div class="sample-main-panel">
          <div class="layui-form-item" style="display: none">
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
                id="square-color-input"
              />
            </div>
            <div class="layui-inline">
              <div id="square-color"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">离地高度</label>
            <div class="layui-input-block">
              <input
                id="square-height"
                value="100"
                type="text"
                name="title"
                lay-verify="title"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item" style="display: none">
            <label class="layui-form-label">拉伸高度</label>
            <div class="layui-input-block">
              <input
                id="square-extrudedHeight"
                type="text"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item" style="display: none">
            <label class="layui-form-label">图片</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="square-image"
                type="text"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item" style="display: none">
            <label class="layui-form-label">X方向重复</label>
            <div class="layui-input-block">
              <input
                id="square-repeatX"
                type="text"
                autocomplete="off"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item" style="display: none">
            <label class="layui-form-label">Y方向重复</label>
            <div class="layui-input-block">
              <input
                id="square-repeatY"
                type="text"
                autocomplete="off"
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
            onclick="deleteSquare()"
            style="
              cursor: pointer;
              float: right;
              line-height: 32px;
              margin-right: 15px;
            "
            >删除正方形</span
          >
        </div>
      </form>
    </div>

    <div id="htmlGraph">我是html元素</div>
  </body>
  <style>
    #htmlGraph {
      width: 200px;
      height: 200px;
      background: linear-gradient(
        -45deg,
        #0acf00 25%,
        #78c9db 0,
        #78c9db 50%,
        #0acf00 0,
        #0acf00 75%,
        #78c9db 0
      );
      background-size: 30px 30px;
      display: none;
      font-size: 28px;
      font-weight: bold;
      line-height: 200px;
      color: red;
      text-align: center;
    }
  </style>
</html>
```
