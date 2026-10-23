# cesium/example/layer/vectorTile/vector-tile-mapgis-4326.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/vectorTile/vector-tile-mapgis-4326.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>矢量瓦片(MapGIS)-4326</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css" />
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer, labelsRenderMode = 'on-screen', igsVectorTileLayer, labelInfoType = 'style1', subLayerId = '市县_label默认'
      // 定义构造函数
      const { IGSVectorTileLayer, LabelClass } = zondy.layer
      // 定义图片对象
      const iconImage = new Image()
      iconImage.src =
        'data:image/image/png;base64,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'

      // 获取注记渲染样式
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/LabelClass.html
      function getLabelingInfo(styleType) {
        switch (styleType) {
          case 'style1':
          default:
            return [
              new LabelClass({
                symbol: {
                  // 填充颜色 rgba or 16进制颜色
                  color: 'rgba(255,255,255,1)',
                  // 描边颜色
                  haloColor: 'rgba(0,0,0,0.5)',
                  // 描边宽度
                  haloSize: 2,
                  // 行高
                  lineHeight: 1.1,
                  // 文本间距
                  letterSpacing: 2,
                  // 字体样式 参考css
                  font: {
                    size: 14,
                    family: '微软雅黑',
                    weight: 'normal',
                    style: 'normal'
                  },
                  // 额外的图标
                  textExtraIcon:iconImage,
                  // 图标的大小
                  textExtraIconSize:20,
                  // 图标方位
                  textExtraIconAnchor:'left'
                },
                // 渲染方式 1.canvas 2.label 3.ground
                renderMode: 'canvas',
                // 最大可见范围
                minScale: 60000000,
                // 最小可见范围
                maxScale: 1,
                // 布局位置 可选 1.above-left 2.above-center 3.above-right 4.center-left 5.center-center 6.center-right 7.below-left 8.below-center 9.below-right
                labelPlacement: 'above-center',
                // 高程模式
                elevationInfo: {
                  mode: 'OnTheGround',
                  offset: 0
                }
              })
            ]
          case 'style2':
            return [
              new LabelClass({
                symbol: {
                  // 填充颜色 rgba or 16进制颜色
                  color: 'rgba(255,0,0,1)',
                  // 描边颜色
                  haloColor: 'rgba(0,0,0,0.5)',
                  // 描边宽度
                  haloSize: 2,
                  // 行高
                  lineHeight: 1.1,
                  // 文本间距
                  letterSpacing: 2,
                  // 字体样式 参考css
                  font: {
                    size: 14,
                    family: '微软雅黑',
                    weight: 'normal',
                    style: 'normal'
                  },
                  // 额外的图标
                  textExtraIcon:iconImage,
                  // 图标的大小
                  textExtraIconSize:20,
                  // 图标方位
                  textExtraIconAnchor:'left'
                },
                // 渲染方式 1.canvas 2.label 3.ground
                renderMode: 'canvas',
                // 最大可见范围
                minScale: 60000000,
                // 最小可见范围
                maxScale: 1,
                // 布局位置 可选 1.above-left 2.above-center 3.above-right 4.center-left 5.center-center 6.center-right 7.below-left 8.below-center 9.below-right
                labelPlacement: 'above-center',
                // 高程模式
                elevationInfo: {
                  mode: 'OnTheGround',
                  offset: 0
                }
              })
            ]
        }
      }

      // 添加IGS瓦片图层
      function addVectorTileLayer() {
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/IGSVectorTileLayer.html
        igsVectorTileLayer = new IGSVectorTileLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/VectorTile/湖北省4326矢量瓦片/VectorTileServer',
          // 渲染模式。on-screen表示使用三维接口实时渲染注记；off-screen表示通过矢量瓦片的方式渲染注记
          labelsRenderMode: labelsRenderMode,
          // 设置子图层sublayers
          sublayers: [
            {
              id: subLayerId,
              labelingInfo: getLabelingInfo(labelInfoType)
            },
            {
              id: '湖北省市级区划_simplerender'
            }
          ]
        })
        // 设置注记样式
        map.add(igsVectorTileLayer)
        //注册图层添加完毕事件
        igsVectorTileLayer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
          flyTo()
        })
      }

      //飞到指定视角
      function flyTo() {
        sceneView.goTo({
          center: [112.21, 31.1, 450000]
        })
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

      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加IGS瓦片图层
        addVectorTileLayer()
        // 初始化示例UI操作
        initUI()
      }

      // 初始化示例UI操作
      function initUI() {
        layui.use(function () {
          // 切换注记渲染方式
          layui.form.on('select(labelMode)', function (data) {
            // 切换三维注记渲染模式
            igsVectorTileLayer.labelsRenderMode = data.value
          })
          // 切换注记样式
          layui.form.on('select(labelStyle)', function (data) {
            // 根据子图层ID来获取子图层对象
            const sublayer = igsVectorTileLayer.findSublayerById(subLayerId)
            // 切换注记样式
            labelInfoType = data.value
            sublayer.labelingInfo = getLabelingInfo(labelInfoType)
          })
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <!--  示例UI  -->
    <div class="layui-panel layui-panel-right" style="width: 320px;z-index: 99999">
        <form class="layui-form" action="">
            <div class="layui-form-item">
                <label class="layui-form-label" style="width: 100px">注记渲染方式</label>
                <div class="layui-input-block layui-input-block-select">
                    <select id="labelMode" name="labelMode" lay-filter="labelMode">
                        <option value="on-screen">Cesium渲染</option>
                        <option value="off-screen">矢量瓦片渲染</option>
                    </select>
                </div>
            </div>
        </form>
        <form class="layui-form" action="">
            <div class="layui-form-item">
                <label class="layui-form-label" style="width: 100px">注记样式切换</label>
                <div class="layui-input-block layui-input-block-select">
                    <select id="labelStyle" name="labelStyle" lay-filter="labelStyle">
                        <option value="style1">样式一</option>
                        <option value="style2">样式二</option>
                    </select>
                </div>
            </div>
        </form>
    </div>
  </body>
</html>
```
