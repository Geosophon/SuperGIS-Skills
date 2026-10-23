# cesium/example/sceneControl/scene/m3d-translucency-control.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/scene/m3d-translucency-control.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>M3D缓存透明度整体控制</title>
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
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/visual.css"
    />
    <script>
      'use strict'
      //定义三维视图的主要类
      let map, sceneView, viewer, layerToChange
      let transparent = 10
      //获取构造函数
      const { Map, layer } = zondy
      const { WMTSLayer } = layer
      const { SceneView } = zondy.cesium

      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        //创建切换Cesium版本的按钮
        createChangeTab()
        //添加M3DLayer
        addM3DLayer()
        //添加天地图
        addTDT()
      }
      //加载天地图
      function addTDT() {
        let TDTLayer = new WMTSLayer({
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
        map = new Map()
        //初始化地图视图对象
        sceneView = new SceneView({
          //视图id
          viewId: 'mapgis-3d-viewer',
          //图层管理容器
          map: map
        })
        //获取视图对象
        viewer = sceneView.getInnerView()
      }

      //展示透明度拉条
      function transparentChange(showSlideBar) {
        if (showSlideBar) {
          addSlideBar()
        }
      }

      //操作面板添加一个拖动条
      function addSlideBar() {
        document.getElementById('slideBarDivPanel').style.display = 'block'
        layui.slider.render({
          elem: '#transparentSlide',
          value: transparent,
          max: 10.0,
          min: 0.0,
          theme: 'rgb(102, 147, 251)',
          //自定义提示文本
          setTips: function (value) {
            return value / 10
          },
          change: function (value) {
            transparent = value
            console.log('value: ', value)
            layerToChange.style = new Cesium.Cesium3DTileStyle({
              color:
                // 非点云类型的模型缓存(b3dm、i3dm等)设置透明度
                'undefined === ${COLOR}.r ? color( "white" ,' +
                transparent / 10 +
                // 点云类型的模型缓存设置透明度
                ') : rgba(${COLOR}.r * 255, ${COLOR}.g * 255, ${COLOR}.b * 255,' +
                transparent / 10 +
                ')'
            })
            transparentChange(false)
          }
        })
      }

      //添加M3DLayer
      function addM3DLayer() {
        let M3DModelCacheLayer = new zondy.layer.M3DModelCacheLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/M3Dv2/zondyOSGB/M3dServer',
          // 初始化参数
          extensionOptions: {
            // 开启自动跳转
            autoReset: true
          }
        })
        map.add(M3DModelCacheLayer)
        // 图层加载完毕
        M3DModelCacheLayer.on(
          zondy.enum.LayerEventType.layerViewCreated,
          function (result) {
            console.log('加载完毕:', result.layer)
            //飞到指定视角
            layerToChange = sceneView.getInnerLayer(M3DModelCacheLayer)
          }
        )
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
    <div
      class="layui-panel layui-panel-right"
      style="height: 65px; width: 196px"
    >
      <button
        type="button"
        onclick="transparentChange(true)"
        class="layui-btn layui-btn-primary layui-btn-fluid"
      >
        调整M3DLayer透明度
      </button>
    </div>
    <div
      class="layui-panel layui-panel-right"
      id="slideBarDivPanel"
      style="top: 90px; height: 95px; width: 350px; display: none"
    >
      <div class="sample-main-panel">
        <div class="slideBarDiv">
          透明度控制：
          <div id="transparentSlide" class="demo-slider"></div>
        </div>
      </div>
    </div>
  </body>
  <style>
    .slideBarDiv {
      margin: 8px 10px;
      color: #fff;
    }

    #transparentSlide {
      width: 200px;
      display: inline-block;
    }

    .layui-slider {
      top: -2px;
      left: 17px;
    }

    .layui-slider-input {
      top: -16px;
      right: -16px;
    }
  </style>
</html>
```
