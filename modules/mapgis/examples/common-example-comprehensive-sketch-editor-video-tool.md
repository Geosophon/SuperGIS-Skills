# common/example/comprehensive/sketch-editor-video-tool.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/comprehensive/sketch-editor-video-tool.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>视频调绘</title>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!-- videojs -->
    <link rel="stylesheet" type="text/css" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/videojs/video-js.min.css"/>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/videojs/video.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/videojs/videojs-flash.min.js"></script>
    <!-- 引入地图引擎库 -->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.css"/>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.js"></script>
    <!-- 获取天地图token -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--video plugin库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-leaflet-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-video-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/sketch-draw-tool/SketchEllipseDrawTool.js"></script>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/analyse.css"/>
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      //取得jquery对象
      let $ = layui.$

      // 定义二维视图的主要类
      let map,
        view,
        videoView,
        videoLayer,
        wmtsLayer,
        sketchStyle,
        snapOption,
        referGeometries
      let selectedSketch,
        mapSketchEditor,
        videoSketchEditor,
        graphicsLayer,
        sketchEnginType,
        sketchEditorObject,
        geometryType,
        calcValueTextFeature,
        calcTextFeatureList = []
      const mockData = {
        videoID: 'xxxx-xxxx-xxxx-xxxx', // 视频id
        videoName: 'zondy_garden', // 视频名称
        // 视频源信息
        videoSource: {
          protocol: 'mp4', // 视频传输协议
          videoUrl:
            'http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/video/zondy_garden.mp4' // 视频服务地址
          // videoUrl: 'rtmp://127.0.0.1:1935/live/hls' // 视频服务地址
          // videoUrl: 'http://YOUR_MAPGIS_HOST:8200/NoneSpatialData/video/scenePro.m3u8' // 视频服务地址
        },
        // 视频配准参数
        videoRegistrationParam: {
          videoRegistrationType: '', // 视频配准的类型：几何多项式模型、有理函数数学模型、局部区域校正模型、卫星传感器模型
          calibrationParam: {
            // 标定配准参数
            groundControlPointList: [
              {
                id: 'GCP1', // 控制点标识
                description: '路弯外侧', // 控制点描述
                pixelX: 896.64, // 控制点在图像上的像素坐标x分量
                pixelY: 446.2429866666666, // 控制点在图像上的像素坐标y分量
                x: 114.40164113946422, // 控制点的地理坐标x分量
                y: 30.466590219808978, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP2', // 控制点标识
                description: '路弯内侧', // 控制点描述
                pixelX: 808.32, // 控制点在图像上的像素坐标x分量
                pixelY: 405.95882666666665, // 控制点在图像上的像素坐标y分量
                x: 114.40169366227067, // 控制点的地理坐标x分量
                y: 30.466554799756626, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP3', // 控制点标识
                description: '花园内道路1', // 控制点描述
                pixelX: 839.04, // 控制点在图像上的像素坐标x分量
                pixelY: 170.00874666666664, // 控制点在图像上的像素坐标y分量
                x: 114.40176655091467, // 控制点的地理坐标x分量
                y: 30.465983254331473, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP4', // 控制点标识
                description: '花园内道路2', // 控制点描述
                pixelX: 737.28, // 控制点在图像上的像素坐标x分量
                pixelY: 233.31242666666665, // 控制点在图像上的像素坐标y分量
                x: 114.4018273347862, // 控制点的地理坐标x分量
                y: 30.466208839683667, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP5', // 控制点标识
                description: '花园内道路3', // 控制点描述
                pixelX: 629.76, // 控制点在图像上的像素坐标x分量
                pixelY: 311.96245333333326, // 控制点在图像上的像素坐标y分量
                x: 114.40190659346297, // 控制点的地理坐标x分量
                y: 30.46645065731433, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP6', // 控制点标识
                description: '花园内道路4', // 控制点描述
                pixelX: 359.03999999999996, // 控制点在图像上的像素坐标x分量
                pixelY: 344.57343999999995, // 控制点在图像上的像素坐标y分量
                x: 114.40211147397734, // 控制点的地理坐标x分量
                y: 30.466598382883507, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP7', // 控制点标识
                description: '花园内道路5', // 控制点描述
                pixelX: 57.599999999999994, // 控制点在图像上的像素坐标x分量
                pixelY: 371.4295466666666, // 控制点在图像上的像素坐标y分量
                x: 114.40232548399688, // 控制点的地理坐标x分量
                y: 30.466748498130617, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP8', // 控制点标识
                description: '花园内小径1', // 控制点描述
                pixelX: 744.9599999999999, // 控制点在图像上的像素坐标x分量
                pixelY: 168.0904533333333, // 控制点在图像上的像素坐标y分量
                x: 114.40189179175361, // 控制点的地理坐标x分量
                y: 30.465992939350418, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP9', // 控制点标识
                description: '花园内小径2', // 控制点描述
                pixelX: 683.52, // 控制点在图像上的像素坐标x分量
                pixelY: 200.70144, // 控制点在图像上的像素坐标y分量
                x: 114.40192898490477, // 控制点的地理坐标x分量
                y: 30.46613512202163, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP10', // 控制点标识
                description: '花园内小径3', // 控制点描述
                pixelX: 637.4399999999999, // 控制点在图像上的像素坐标x分量
                pixelY: 225.6392533333333, // 控制点在图像上的像素坐标y分量
                x: 114.40196776994985, // 控制点的地理坐标x分量
                y: 30.466237705623186, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP11', // 控制点标识
                description: '花园内小径4', // 控制点描述
                pixelX: 547.1999999999999, // 控制点在图像上的像素坐标x分量
                pixelY: 271.6782933333333, // 控制点在图像上的像素坐标y分量
                x: 114.40201696007567, // 控制点的地理坐标x分量
                y: 30.46638409698472, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP12', // 控制点标识
                description: '花园内小径5', // 控制点描述
                pixelX: 399.35999999999996, // 控制点在图像上的像素坐标x分量
                pixelY: 283.1880533333333, // 控制点在图像上的像素坐标y分量
                x: 114.4021436510831, // 控制点的地理坐标x分量
                y: 30.466484759320235, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP13', // 控制点标识
                description: '花园内小径6', // 控制点描述
                pixelX: 299.52, // 控制点在图像上的像素坐标x分量
                pixelY: 296.61610666666667, // 控制点在图像上的像素坐标y分量
                x: 114.40223611073817, // 控制点的地理坐标x分量
                y: 30.466552606846683, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP14', // 控制点标识
                description: '花园内小径7', // 控制点描述
                pixelX: 122.88, // 控制点在图像上的像素坐标x分量
                pixelY: 313.88074666666665, // 控制点在图像上的像素坐标y分量
                x: 114.40236898366899, // 控制点的地理坐标x分量
                y: 30.466648994333596, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP15', // 控制点标识
                description: '花园外道路1', // 控制点描述
                pixelX: 618.24, // 控制点在图像上的像素坐标x分量
                pixelY: 164.25386666666665, // 控制点在图像上的像素坐标y分量
                x: 114.40206822528047, // 控制点的地理坐标x分量
                y: 30.46605646043939, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP16', // 控制点标识
                description: '花园外道路2', // 控制点描述
                pixelX: 577.92, // 控制点在图像上的像素坐标x分量
                pixelY: 183.43679999999998, // 控制点在图像上的像素坐标y分量
                x: 114.40209620617678, // 控制点的地理坐标x分量
                y: 30.466151993167, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP17', // 控制点标识
                description: '花园外道路3', // 控制点描述
                pixelX: 493.43999999999994, // 控制点在图像上的像素坐标x分量
                pixelY: 221.80266666666662, // 控制点在图像上的像素坐标y分量
                x: 114.40214557052504, // 控制点的地理坐标x分量
                y: 30.466316742758217, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP18', // 控制点标识
                description: '花园外道路4', // 控制点描述
                pixelX: 341.76, // 控制点在图像上的像素坐标x分量
                pixelY: 239.06730666666664, // 控制点在图像上的像素坐标y分量
                x: 114.40228934952393, // 控制点的地理坐标x分量
                y: 30.466407142080268, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP19', // 控制点标识
                description: '花园外道路5', // 控制点描述
                pixelX: 261.12, // 控制点在图像上的像素坐标x分量
                pixelY: 244.82218666666662, // 控制点在图像上的像素坐标y分量
                x: 114.402354530087, // 控制点的地理坐标x分量
                y: 30.466455553818882, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              },
              {
                id: 'GCP20', // 控制点标识
                description: '道路叉口', // 控制点描述
                pixelX: 372.47999999999996, // 控制点在图像上的像素坐标x分量
                pixelY: 450.0795733333333, // 控制点在图像上的像素坐标y分量
                x: 114.40197627221453, // 控制点的地理坐标x分量
                y: 30.46673837176252, // 控制点的地理坐标y分量
                z: 0 // 控制点的地理坐标的高程
              }
            ]
          },
          // 相机内外参数（预留，用于实现通过相机参数配准）
          cameraParam: {
            cameraPosition: ['x', 'y', 'z'], // 相机位置
            // 相机姿态
            orientation: {
              heading: '', // 方向角
              pitch: '', // 俯仰角
              roll: '' // 滚动角
            },
            hFOV: '', // 水平视场角
            vFOV: '' // 垂直视场角
          }
        },
        version: '' // 元数据的版本，用于实现版本的兼容。
      }

      let _sketchVertexStyle, _sketchSelectVertexStyle
      // ES5引入方式
      const { Polygon, Point, GeometryEngine } = zondy.geometry
      const { GeometryServer } = zondy.service
      const {
        FetchMethod,
        SketchDataType,
        SketchEditorToolEventType,
        SketchEditorState,
        SketchEditorEventType,
        ViewEventType,
        LinearUnits
      } = zondy.enum
      const { WMTSLayer, GraphicsLayer, IGSFeatureLayer, VideoLayer } =
        zondy.layer
      const {
        Map,
        Color,
        Feature,
        SpatialReference
      } = zondy
      const { SketchStyle } = zondy.tool.sketch
      const {
        SimpleFillSymbol,
        SimpleLineSymbol,
        SimpleMarkerSymbol,
        TextSymbol
      } = zondy.symbol

      const { SimpleRenderer } = zondy.renderer
      // 初始化地图
      function init() {
        // 初始化图层管理容器
        map = new zondy.Map()
        // 初始化球体
        initViewer()
        // 加载天地图
        addTDTLayer()
        //初始
        initVideoViewer()
        addVideoLayer()
        //添加草图几何图形图层
        addGraphicsLayer()
        // 初始化示例UI操作
        initUI()
        // 初始化草图编辑对象
        view.on(ViewEventType.loaded, () => {
          initSketchEditor()
        })
        // 初始化视频草图编辑对象
        videoView.on(ViewEventType.loaded, () => {
          initVideoSketchEditor()
          sketchEnginType = 'video'
          sketchEditorObject = videoSketchEditor
        })
      }
      // 初始二维地图
      function initViewer() {
        // 初始化地图视图对象
        view = new zondy.leaflet.MapView({
          // 视图id
          viewId: 'mapgis-2d-viewer',
          // 图层管理容器
          map: map,
          center: new Point({
            coordinates: [114.40196868132195, 30.466500851399907]
          }),
          zoom: 18
        })
      }

      function initVideoViewer() {
        //初始化地图视图对象
        videoView = new zondy.video.MapView({
          //视图id
          viewId: 'mapgis-video-viewer',
          //图层管理容器
          map: map
        })
      }

      function addVideoLayer() {
        videoLayer = new VideoLayer({
          source: mockData
        })
        map.add(videoLayer)
      }

      // 初始化加载天地图
      function addTDTLayer() {
        wmtsLayer = new zondy.layer.WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/vec_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(wmtsLayer)
      }

      // 添加几何图形图层
      function addGraphicsLayer() {
        graphicsLayer = new GraphicsLayer()
        map.add(graphicsLayer)
      }

      // 初始化草图编辑对象
      function initSketchEditor() {
        snapOption = {
          isSnapVertexCoincident: true,
          isSnapVertexInLine: true,
          isSnapParallel: true,
          isSnapPerpendicular: true,
          snapSketchGeometry: true
        }
        mapSketchEditor = new zondy.leaflet.tool.sketch.SketchEditor({
          view: view,
          layer: graphicsLayer
          // snapOption: snapOption
        })
        // 初始化草图编辑器事件
        initSketchEvent(mapSketchEditor)
      }

      // 初始化草图编辑对象
      function initVideoSketchEditor() {
        videoSketchEditor = new zondy.video.tool.sketch.SketchEditor({
          view: videoView,
          layer: graphicsLayer
        })
        // 初始化草图编辑器事件
        initSketchEvent(videoSketchEditor)
      }

      // 计算几何图形面积或长度
      function calcGeometry(geometry) {
        let calcValue
        if (
          geometry.type === 'Polygon' ||
          geometry.type === 'Extent' ||
          geometry.type === 'Circle'
        ) {
          calcValue = calcValue = GeometryEngine.geodesicArea(
            geometry,
            LinearUnits.meters
          ).toFixed(2)
        } else if (geometry.type === 'LineString') {
          calcValue = GeometryEngine.geodesicLength(
            geometry,
            LinearUnits.meters
          ).toFixed(2)
        }
        return calcValue
      }

      // 计算结果加到图层上
      function addCalcFeatureToLayer(geometry, text, id) {
        let centerText
        if (
          geometry.type === 'Polygon' ||
          geometry.type === 'LineString' ||
          geometry.type === 'Circle'
        ) {
          centerText = geometry.extent.center
        } else if (geometry.type === 'Extent') {
          centerText = geometry.center
        }
        // 添加计算面积或周长的文本
        const textFeature = calcTextFeatureList.find((item) => item.id === id)
        if (!textFeature) {
          calcValueTextFeature = new Feature({
            geometry: centerText,
            symbol: new TextSymbol({
              // 字体颜色
              color: new Color(255, 255, 0, 1),
              // 字体内容，如果是服务端数据，可不填
              text: text,
              // 字体样式
              font: {
                // 字体
                family: '微软雅黑',
                // 文字大小，单位像素
                size: 12,
                // 文字是否为斜体，正常模式
                style: 'normal',
                // 文字粗细
                weight: 'normal'
              }
            })
          })
          graphicsLayer.add(calcValueTextFeature)
          calcTextFeatureList.push({
            id: id,
            feature: calcValueTextFeature
          })
        } else {
          calcValueTextFeature.geometry = centerText
          calcValueTextFeature.symbol = new TextSymbol({
            // 字体颜色
            color: new Color(255, 255, 0, 1),
            // 字体内容，如果是服务端数据，可不填
            text: text,
            // 字体样式
            font: {
              // 字体
              family: '微软雅黑',
              // 文字大小，单位像素
              size: 14,
              // 文字是否为斜体，正常模式
              style: 'normal',
              // 文字粗细
              weight: 'normal'
            }
          })
        }
      }

      // 初始化草图编辑器事件
      function initSketchEvent(sketchEditor) {
        // 注册草图编辑器 创建时事件
        sketchEditor.on(SketchEditorEventType.create, (event) => {
          // 视图草图图形绘制完毕后，加载到传入其他地图的graphicLayer中
          if (event.state === SketchEditorState.active) {
            if (event && event.feature && event.feature.geometry) {
              const geometry = event.feature.geometry
              const value = calcGeometry(geometry)
              if (value) {
                addCalcFeatureToLayer(geometry, value, event.feature.id)
              }
            }
          }
        })
        // 注册草图编辑器 更新时事件
        sketchEditor.on(SketchEditorEventType.update, (event) => {
          // 视图草图图形编辑完毕后，加载到传入其他地图的graphicLayer中
          // if (event.state === SketchEditorState.complete) {
          if (event.state === SketchEditorState.active) {
            if (event && event.feature && event.feature.geometry) {
              const geometry = event.feature.geometry
              const value = calcGeometry(geometry)
              if (value) {
                addCalcFeatureToLayer(geometry, value, event.feature.id)
              }
            }
          }
          // 设置撤销回退按钮的状态
          if (event.state === SketchEditorState.active) {
            $('#undo').removeClass('layui-btn-disabled').attr('disabled', false)
          }
          if (event.state === SketchEditorState.complete) {
            $('#undo').addClass('layui-btn-disabled').attr('disabled', true)
            $('#redo').addClass('layui-btn-disabled').attr('disabled', true)
          }
        })

        // 注册草图编辑器 撤销事件
        sketchEditor.on(SketchEditorEventType.undo, (event) => {
          if (event && event.feature && event.feature.geometry) {
            const geometry = event.feature.geometry
            const value = calcGeometry(geometry)
            if (value) {
              addCalcFeatureToLayer(geometry, value, event.feature.id)
            }
          }
        })
        // 注册草图编辑器 回退事件
        sketchEditor.on(SketchEditorEventType.redo, (event) => {
          if (event && event.feature && event.feature.geometry) {
            const geometry = event.feature.geometry
            const value = calcGeometry(geometry)
            if (value) {
              addCalcFeatureToLayer(geometry, value, event.feature.id)
            }
          }
        })
      }

      //初始化示例UI操作
      function initUI() {
        $('#undo').addClass('layui-btn-disabled').attr('disabled', true)
        $('#redo').addClass('layui-btn-disabled').attr('disabled', true)
        layui.use(function () {
          var layer = layui.layer,
            tips
          const form = layui.form
          form.on('select(drawType)', function (data) {
            sketchEnginType = data.value
            if (sketchEnginType === 'video') {
              sketchEditorObject = videoSketchEditor
            } else {
              sketchEditorObject = mapSketchEditor
            }
          })
          form.on('select(drawOperation)', function (data) {
            geometryType = data.value
          })
          form.on('select(dataSource)', function (data) {
            // 设置点几何图形的符号为上一次的SimpleMarkerSymbol
            setSketchPointSymbol()
            switch (data.value) {
              case 'addZondy':
              default:
                addZondy()
                break
            }
          })
          $('#stop').on({
            mouseenter: function () {
              var that = this
              tips = layer.tips(
                "<span style='font-size:14px'>结束本次绘制并移除当前绘制内容</span>",
                that,
                {
                  tips: [3, '#2C2C2C'],
                  time: 0,
                  area: 'auto',
                  maxWidth: 200
                }
              )
            },
            mouseleave: function () {
              layer.close(tips)
            },
            click: function () {
              stop()
            }
          })
          $('#remove').on({
            mouseenter: function () {
              var that = this
              tips = layer.tips(
                "<span style='font-size:14px'>移除选中的草图</span>",
                that,
                {
                  tips: [3, '#2C2C2C'],
                  time: 0,
                  area: 'auto',
                  maxWidth: 200
                }
              )
            },
            mouseleave: function () {
              layer.close(tips)
            }
          })
          $('#undo').on({
            mouseenter: function () {
              var that = this
              tips = layer.tips(
                "<span style='font-size:14px'>撤销当前编辑操作</span>",
                that,
                {
                  tips: [3, '#2C2C2C'],
                  time: 0,
                  area: 'auto',
                  maxWidth: 200
                }
              )
            },
            mouseleave: function () {
              layer.close(tips)
            },
            click: function () {
              undo()
            }
          }),
            $('#redo').on({
              mouseenter: function () {
                var that = this
                tips = layer.tips(
                  "<span style='font-size:14px'>恢复被撤销的内容，撤销操作后使用</span>",
                  that,
                  {
                    tips: [3, '#2C2C2C'],
                    time: 0,
                    area: 'auto',
                    maxWidth: 200
                  }
                )
              },
              mouseleave: function () {
                layer.close(tips)
              },
              click: function () {
                redo()
              }
            })
          $('#setSketchStyle').on({
            mouseenter: function () {
              var that = this
              tips = layer.tips(
                "<span style='font-size:14px'>点击后，再绘制草图，样式更新</span>",
                that,
                {
                  tips: [3, '#2C2C2C'],
                  time: 0,
                  area: 'auto',
                  maxWidth: 200
                }
              )
            },
            mouseleave: function () {
              layer.close(tips)
            },
            click: function () {
              setSketchStyle()
            }
          })
          $('#instructions').on({
            mouseenter: function () {
              var that = this
              tips = layer.tips(
                "<p style='font-size:14px'><span style='font-weight:bold'>鼠标绘制：</span>点击要绘制图形按钮，不同图形绘制操作如下：</p><p style='font-size:14px;text-indent:2em'>绘制线、区、手绘线、手绘区、三角形：左键点击开始绘制，继续点击左键绘制下一顶点；双击左键完成绘制。</p><p style='font-size:14px;text-indent:2em'>绘制圆形、椭圆：按下左键绘制圆心，不要松开左键，拖拽鼠标添加半径，松开左键圆形绘制完成；</p><p style='font-size:14px;text-indent:2em'>绘制矩形：按下左键绘制矩形左上角顶点，不要松开左键，拖拽鼠标添加矩形，松开左键矩形绘制完成。</p><p style='font-size:14px'><span style='font-weight:bold'>图形整体编辑：</span>左键点击选中图形，可进行图形整体编辑操作，如移动、缩放；</p><p style='font-size:14px;text-indent:2em'>移动草图：图形整体编辑状态下，左键长按拖动草图；</p><p style='font-size:14px;text-indent:2em'>缩放草图：图形整体编辑状态下，拉伸图形选择框顶点实现草图缩放。</p><p style='font-size:14px'><span style='font-weight:bold'>顶点编辑：</span>图形整体编辑状态下，再次左键点击草图，进入顶点编辑状态；</p><p style='font-size:14px;text-indent:2em'>移动图形顶点：顶点编辑状态下，左键拖动图形顶点，改变图形顶点位置；</p><p style='font-size:14px;text-indent:2em'>增加图形顶点：顶点编辑状态下，左键拖动图形中点，增加图形顶点。</p>",
                that,
                {
                  tips: [3, '#2C2C2C'],
                  time: 0,
                  area: 'auto',
                  maxWidth: 550
                }
              )
            },
            mouseleave: function () {
              layer.close(tips)
            }
          })
        })
      }

      // 绘制点
      function draw() {
        let sketchEditorObject
        if (sketchEnginType === 'video') {
          sketchEditorObject = videoSketchEditor
        } else {
          sketchEditorObject = mapSketchEditor
        }
        switch (geometryType) {
          case 'point':
          default:
            addPoint(sketchEditorObject)
            break
          case 'polyline':
            addPolyline(sketchEditorObject)
            break
          case 'polygon':
            addPolygon(sketchEditorObject)
            break
          case 'circle':
            addCircle(sketchEditorObject)
            break
          case 'rectangle':
            addRectangle(sketchEditorObject)
            break
          case 'freehandPolygon':
            addFreehandPolygon(sketchEditorObject)
            break
          case 'freehandPolyline':
            addFreehandPolyline(sketchEditorObject)
            break
          case 'triangle':
            addTriangle(sketchEditorObject)
            break
          case 'ellipse':
            addEllipse(sketchEditorObject)
            break
          case 'text':
            addText(sketchEditorObject)
            break
        }
      }

      // 绘制点
      function addPoint(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.POINT)
      }

      // 绘制线
      function addPolyline(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.POLYLINE)
      }

      // 绘制区
      function addPolygon(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.POLYGON)
      }

      // 绘制圆
      function addCircle(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.CIRCLE)
      }

      // 绘制矩形
      function addRectangle(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.RECTANGLE)
      }

      // 绘制手绘区
      function addFreehandPolygon(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.FREEHANDPOLYGON)
      }

      // 绘制手绘线
      function addFreehandPolyline(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.FREEHANDPOLYLINE)
      }

      // 绘制三角形
      function addTriangle(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.POLYGON, { vertexNumber: 3 })
      }

      // 绘制椭圆
      function addEllipse(sketchEditorObject) {
        sketchEditorObject.startCustomDrawTool(SketchEllipseDrawTool, 'ellipse')
      }

      // 设置草图点为文字样式
      function setSketchTextSymbol(textContent = '默认文字') {
        sketchEditorObject.sketchStyle.vertexStyle = new TextSymbol({
          // 字体颜色
          color: new Color(24, 144, 255, 1),
          // 字体内容，如果是服务端数据，可不填
          text: textContent,
          // 字体样式
          font: {
            // 字体
            family: '微软雅黑',
            // 文字大小，单位像素
            size: 20,
            // 文字是否为斜体，正常模式
            style: 'normal',
            // 文字粗细
            weight: 'normal'
          }
        })
        sketchEditorObject.sketchStyle.selectVertexStyle = new TextSymbol({
          // 字体颜色
          color: new Color(241, 188, 0, 1),
          // 字体内容，如果是服务端数据，可不填
          text: textContent,
          // 字体样式
          font: {
            // 字体
            family: '微软雅黑',
            // 文字大小，单位像素
            size: 20,
            // 文字是否为斜体，正常模式
            style: 'normal',
            // 文字粗细
            weight: 'normal'
          }
        })
        sketchEditorObject.setSketchStyle(sketchEditorObject.sketchStyle)
      }

      // 草图文字恢复成点样式
      function setSketchPointSymbol() {
        if (_sketchVertexStyle) {
          sketchEditorObject.sketchStyle.vertexStyle = _sketchVertexStyle
        }
        if (_sketchSelectVertexStyle) {
          sketchEditorObject.sketchStyle.selectVertexStyle =
            _sketchSelectVertexStyle
        }
        sketchEditorObject.setSketchStyle(sketchEditorObject.sketchStyle)
      }

      // 绘制文字
      function addText(sketchEditorObject) {
        sketchEditorObject.start(SketchDataType.TEXT)
      }

      // 撤销
      function undo() {
        sketchEditorObject.undo()
        // 更新撤销回退按钮状态
        if (sketchEditorObject.canRedo()) {
          $('#redo').removeClass('layui-btn-disabled').attr('disabled', false)
        } else {
          $('#redo').addClass('layui-btn-disabled').attr('disabled', true)
        }
        if (sketchEditorObject.canUndo()) {
          $('#undo').removeClass('layui-btn-disabled').attr('disabled', false)
        } else {
          $('#undo').addClass('layui-btn-disabled').attr('disabled', true)
        }
      }

      // 恢复，恢复撤销的内容
      function redo() {
        sketchEditorObject.redo()
        // 更新撤销回退按钮状态
        if (sketchEditorObject.canRedo()) {
          $('#redo').removeClass('layui-btn-disabled').attr('disabled', false)
        } else {
          $('#redo').addClass('layui-btn-disabled').attr('disabled', true)
        }
        if (sketchEditorObject.canUndo()) {
          $('#undo').removeClass('layui-btn-disabled').attr('disabled', false)
        } else {
          $('#undo').addClass('layui-btn-disabled').attr('disabled', true)
        }
      }

      // 停止绘制
      function stop() {
        sketchEditorObject.stop()
      }

      // 移除选中草图
      function removeSelectedSketch() {
        const featureId =
          sketchEditorObject?._drawTool?.sketchStage?.entityGraphic?.id
        if (!featureId) {
          return
        }
        // 移除计算文字
        let calcTextFeature, featureIndex
        calcTextFeatureList.forEach((item, index) => {
          if (item.id === featureId) {
            calcTextFeature = item.feature
            featureIndex = index
          }
        })
        if (calcTextFeature) {
          graphicsLayer.remove(calcTextFeature)
          calcTextFeatureList.splice(featureIndex, 1)
        }
        // 移除选中的草图图形
        sketchEditorObject.remove()
      }

      // 设置草图初始绘制时样式
      function setSketchStyle() {
        sketchStyle = new SketchStyle({
          // 草图点样式
          vertexStyle: new SimpleMarkerSymbol({
            color: new Color(102, 142, 141, 1),
            size: 10,
            outline: new SimpleLineSymbol({
              color: new Color(255, 255, 255, 1),
              width: 3
            })
          }),
          // 草图文字样式
          textStyle: new TextSymbol({
            // 字体颜色
            color: new Color(102, 142, 141, 1),
            // 字体内容，如果是服务端数据，可不填
            text: '默认文字',
            // 字体样式
            font: {
              // 字体
              family: '微软雅黑',
              // 文字大小，单位像素
              size: 20,
              // 文字是否为斜体，正常模式
              style: 'normal',
              // 文字粗细
              weight: 'normal'
            }
          }),
          // 草图线样式
          lineStyle: new SimpleLineSymbol({
            color: new Color(102, 142, 141, 1),
            width: 3
          }),
          // 草图区样式
          fillStyle: new SimpleFillSymbol({
            color: new Color(170, 237, 235, 0.5),
            outline: new SimpleLineSymbol({
              color: new Color(102, 142, 141, 1),
              width: 2
            })
          }),
          // 草图选中时，选中框样式
          selectBoxStyle: new SimpleFillSymbol({
            color: new Color(255, 127, 0, 0.3),
            outline: new SimpleLineSymbol({
              color: new Color(252, 91, 59, 1),
              width: 1
            })
          }),
          // 草图选中时，选中框顶点样式
          selectBoxVertexStyle: new SimpleMarkerSymbol({
            color: new Color(255, 255, 255, 1),
            size: 9,
            outline: new SimpleLineSymbol({
              color: new Color(251, 91, 59, 1),
              width: 3
            })
          }),
          // 草图选中时，被编辑顶点样式
          selectVertexStyle: new SimpleMarkerSymbol({
            color: new Color(251, 91, 59, 1),
            size: 9,
            outline: new SimpleLineSymbol({
              color: new Color(251, 255, 255, 1),
              width: 3
            })
          }),
          // 草图选中时，被编辑中点样式
          selectMidVertexStyle: new SimpleMarkerSymbol({
            color: new Color(255, 255, 255, 1),
            size: 7,
            outline: new SimpleLineSymbol({
              color: new Color(251, 91, 59, 1),
              width: 1
            })
          }),
          // 草图文字选中时，被编辑文字样式
          selectTextStyle: new TextSymbol({
            // 字体颜色
            color: new Color(255, 127, 0, 1),
            // 字体内容，如果是服务端数据，可不填
            text: '默认文字',
            // 字体样式
            font: {
              // 字体
              family: '微软雅黑',
              // 文字大小，单位像素
              size: 20,
              // 文字是否为斜体，正常模式
              style: 'normal',
              // 文字粗细
              weight: 'normal'
            }
          })
        })
        sketchEditorObject.setSketchStyle(sketchStyle)
      }

      function addZondy() {
        const zondyPolygon = new Polygon({
          spatialReference: new SpatialReference({ wkid: 4490 }),
          coordinates: [
            [
              [114.4023642625963, 30.466514516791534],
              [114.40238440533662, 30.46681574126047],
              [114.40192951121706, 30.466415325301874],
              [114.40183289213863, 30.466032475510982],
              [114.40201583949492, 30.46606984490712],
              [114.40208377093475, 30.466302554480716],
              [114.4023642625963, 30.466514516791534]
            ]
          ]
        })
        sketchEditorObject.start(zondyPolygon)
      }
    </script>
  </head>

  <body onload="init();">
    <div id="mapgis-2d-viewer" style="position: absolute; width: 100%; height: 100%"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item" style="width: 400px">
          <label class="layui-form-label" style="width: 60px">标绘类型: </label>
          <div class="layui-input-inline layui-input-inline-select">
            <select
              id="drawType"
              name="drawType"
              lay-verify="required"
              lay-filter="drawType"
            >
              <option value="video" selected>视频调绘</option>
              <option value="map">地图调绘</option>
            </select>
          </div>
        </div>
        <div class="layui-form-item" style="width: 400px">
          <label class="layui-form-label" style="width: 60px">绘制图形: </label>
          <div class="layui-input-inline layui-input-inline-select">
            <select
              id="drawOperation"
              name="drawOperation"
              lay-filter="drawOperation"
            >
              <option value="point">点</option>
              <option value="polyline">线</option>
              <option value="polygon">区</option>
              <option value="circle">圆</option>
              <option value="ellipse">椭圆</option>
              <option value="rectangle">矩形</option>
              <option value="freehandPolygon">手绘区</option>
              <option value="freehandPolyline">手绘线</option>
              <option value="triangle">三角形</option>
              <option value="text">文字</option>
            </select>
          </div>
          <button
            type="button"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="draw()"
          >
            绘制
          </button>
          <button
            type="button"
            id="stop"
            class="layui-btn layui-btn-sm layui-btn-normal"
          >
            停止绘制
          </button>
        </div>
        <div class="layui-form-item" style="width: 300px">
          <label class="layui-form-label" style="width: 60px">图形数据: </label>
          <div class="layui-input-inline layui-input-inline-select">
            <select id="dataSource" name="dataSource" lay-filter="dataSource">
              <option value="">-请选择-</option>
              <option value="addZondy">添加中地花园</option>
            </select>
          </div>
        </div>
        <div class="layui-form-item">
          <button
            type="button"
            id="undo"
            class="layui-btn layui-btn-sm layui-btn-normal"
          >
            撤销
          </button>
          <button
            type="button"
            id="redo"
            class="layui-btn layui-btn-sm layui-btn-normal"
          >
            恢复
          </button>
          <button
            type="button"
            id="setSketchStyle"
            class="layui-btn layui-btn-sm layui-btn-normal"
          >
            设置草图样式
          </button>
        </div>
        <div class="layui-form-item" style="width: 400px">
          <button
            type="button"
            id="remove"
            class="layui-btn layui-btn-sm layui-btn-normal"
            onclick="removeSelectedSketch()"
          >
            移除选中草图
          </button>

          <button
            type="button"
            id="instructions"
            class="layui-btn layui-btn-sm layui-btn-normal"
            style="right: 0; position: absolute"
          >
            操作说明
          </button>
        </div>
      </form>
    </div>
    <div id="mapgis-video-viewer"></div>
    <style>
      .layui-panel {
        width: auto;
      }
      #mapgis-video-viewer {
        width: 500px;
        height: 281px;
        position: absolute;
        right: 0px;
        bottom: 0px;
        border: 2px solid #ff0000;
        z-index: 10000;
      }
      .layui-btn-normal {
        margin-right: 1px !important;
        font-size: 15px;
        padding: 0px 7px;
      }
    </style>
  </body>
</html>
```
