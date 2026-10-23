# cesium/example/sceneControl/scene/pyramid-translucency-control.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/sceneControl/scene/pyramid-translucency-control.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
  <title>金字塔缓存透明度整体控制</title>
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
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css" />
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/visual.css" />
  <script>
    'use strict'
    //定义三维视图的主要类
    let map, sceneView, viewer, layerToChange
    let transparent = 5
    //获取构造函数
    const { Map, layer } = zondy
    const { WMTSLayer } = layer
    const { SceneView } = zondy.cesium

    const url = 'http://YOUR_MAPGIS_HOST:8200/3DData/ModelCache/M3D/2.1/wujiangdizhiti_21_jzt/wujiangdizhiti_21_jzt.mcj'
    //地图初始化函数
    function init() {
      //初始化三维球体
      initViewer()
      //创建切换Cesium版本的按钮
      createChangeTab()
      addModel(url)
      initUI()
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
      viewer.scene.globe.show = false;
      // 针对cesium10.7.4.10版本隐藏大气环境光
      if (viewer.scene.skyAtmosphere) {
        viewer.scene.skyAtmosphere.show = false;
      }
      if (viewer.scene.sun.show) {
        viewer.scene.sun.show = false;
      }
      if (viewer.scene.moon.show) {
        viewer.scene.moon.show = false;
      }
      if (viewer.scene.globe.showGroundAtmosphere) {
        viewer.scene.globe.showGroundAtmosphere = false;
      }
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

    function addModel(url, deleteVerticalPlane) {
      let M3DLayer = new zondy.layer.M3DModelCacheLayer({
        url: url,
        // 初始化参数
        extensionOptions: {
          autoReset: true,
          // 使用隐藏金字塔缓存模型的垂直竖面，需要数据中将竖面的tid或oid写为0
          deleteVerticalPlane: deleteVerticalPlane
        }
      });
      map.add(M3DLayer);
      M3DLayer.on("layerview-created", function (result) {
        layerToChange = sceneView.getInnerLayer(result.layer)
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
      })
    }
    function initUI() {
      layui.use(function () {
        // 部分模型显隐
        layui.form.on('switch(model-show)', function (data) {
          viewer.scene.primitives.remove(layerToChange)
          addModel(url, data.elem.checked)
        })
      })
    }
  </script>
</head>

<body onload="init()">
  <div id="mapgis-3d-viewer"></div>
  <div class="layui-panel layui-panel-right" id="layui-panel-right">
    <form class="layui-form" action="">
      <div class="layui-form-item item-model-show" style="height: 40px; width: 196px">
        <button type="button" onclick="transparentChange(true)" class="layui-btn layui-btn-primary layui-btn-fluid">
          调整M3DLayer透明度
        </button>
      </div>
      <div class="layui-form-item item-model-show">
        <label class="layui-form-label">
          <span class="switch-title">隐藏竖直面</span>
        </label>
        <div class="layui-input-block">
          <input type="checkbox" lay-filter="model-show" lay-skin="switch" lay-text="隐藏|显示" />
        </div>
      </div>
    </form>
  </div>
  <div class="layui-panel layui-panel-right" id="slideBarDivPanel"
    style="top: 110px; height: 95px; width: 336px; display: none">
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

  .layui-panel-right {
    width: 336px;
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
