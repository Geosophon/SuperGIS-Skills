# common/example/layers/sceneLayer/mapgis-annotation-server.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/layers/sceneLayer/mapgis-annotation-server.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta
      name="viewport"
      content="initial-scale=1,maximum-scale=1,user-scalable=no"
    />
    <title>MapGIS注记服务</title>
    <!--引入Cesium.js库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Cesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--cesium样式-->
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Widgets/widgets.css"
    />
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/MapGIS/css/mapgis.css"
    />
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
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer, labelLayer
      let deconflictionStrategy = 'static'

      // 添加注记图层
      function addLabelLayer() {
        labelLayer = new zondy.layer.IGSSceneLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:6163/igs/rest/g3d/HkPOI',
          // 设置场景初始化参数
          scenes: [
            {
              // 设置子图层初始化参数
              sublayers: [
                {
                  // 子图层id
                  id: '0',
                  labelingInfo: [
                    new zondy.layer.LabelClass({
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
                        letterSpacing: '2px',
                        // 字体样式 参考css
                        font: {
                          size: 12,
                          family: '微软雅黑',
                          weight: 'normal',
                          style: 'normal'
                        }
                      },
                      // 渲染方式 1.canvas 2.label 3.ground
                      renderMode: 'canvas',
                      // 注记位置
                      labelPlacement: 'above-center',
                      // 缩放
                      scale: 1,
                      // 注记避让 1.'static'默认避让策略 2.'none' 无避让策略
                      deconflictionStrategy: deconflictionStrategy
                    })
                  ]
                }
              ]
            }
          ]
        })
        map.add(labelLayer)
      }

      // 删除注记图层
      function removeLabelLayer() {
        map.remove(labelLayer)
      }

      //添加地形数据
      function addTerrain() {
        //添加地形数据
        let igsSceneLayer = new zondy.layer.IGSSceneLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/HkTerrain/SceneServer'
        })
        map.add(igsSceneLayer)
      }

      //视点跳转
      function flyTo() {
        //跳转视点
        sceneView.flyTo({
          center: [114.164222, 22.402165, 1000],
          duration: 2,
          orientation: {
            heading: Cesium.Math.toRadians(90), //绕垂直于地心的轴旋转 ,相当于头部左右转
            pitch: Cesium.Math.toRadians(-20), //绕经度线旋转， 相当于头部上下
            roll: Cesium.Math.toRadians(0) //绕纬度线旋转 ，面对的一面瞬时针转
          }
        })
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
        //打开深度检测
        viewer.scene.globe.depthTestAgainstTerrain = true
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          // 是否允许注记覆盖
          layui.form.on('switch(deconflictionStrategy)', function (data) {
            deconflictionStrategy = data.elem.checked ? 'static' : 'none'
            // 删除注记图层
            removeLabelLayer()
            // 重新添加注记图层
            addLabelLayer()
          })
        })
      }

      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        //添加地形数据
        addTerrain()
        //添加天地图
        addTDT()
        //视点跳转
        flyTo()
        //初始化UI
        initUI()
        //添加注记图层
        addLabelLayer()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label">注记避让</label>
          <div class="layui-input-block">
            <input
              type="checkbox"
              lay-filter="deconflictionStrategy"
              lay-skin="switch"
              lay-text="开启|关闭"
              checked
            />
          </div>
        </div>
      </form>
    </div>
    <style type="text/css">
      .layui-form-switch {
        margin-top: 5px;
      }
    </style>
  </body>
</html>
```
