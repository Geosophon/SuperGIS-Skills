# cesium/example/visualization/themeLayer/unique-m3d2-model.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/visualization/themeLayer/unique-m3d2-model.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta charset='utf-8' />
  <meta name='viewport' content='initial-scale=1,maximum-scale=1,user-scalable=no' />
  <title>M3D-单值专题图</title>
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
  <script>
    'use strict';
    //定义三维视图的主要类
    let map, sceneView, viewer, layer, rendererUnique1, rendererUnique2;


    //设置专题图参数
    function setRender1() {
      //单值专题图参数
      // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/UniqueValueRenderer.html
      rendererUnique1 = new zondy.renderer.UniqueValueRenderer({
        // 专题图过滤字段名
        field: "Floor",
        // 单值专题图过滤条件数组
        uniqueValueInfos: []
      });
      //初始化专题图着色参数，设置oid从1到20000的颜色
      for (let i = 1; i < 6; i++) {
        rendererUnique1.uniqueValueInfos.push({
          // 指定字段下的要素值，具有此值的要素将使用给定的符号可视化
          value: i,
          // 匹配到该值后的样式
          // M3D专题图仅支持SimpleFillSymbol符号
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/SimpleFillSymbol.html
          symbol: new zondy.symbol.SimpleFillSymbol({
            // 填充颜色
            color: new zondy.Color(240, 100, 240, 1)
          })
        });
      }
    }

    //设置专题图参数
    function setRender2() {
      //单值专题图参数
      rendererUnique2 = new zondy.renderer.UniqueValueRenderer({
        // 专题图过滤字段名
        field: "Floor",
        // 单值专题图过滤条件数组
        uniqueValueInfos: []
      });
      //初始化专题图着色参数，设置oid从1到20000的颜色
      for (let i = 1; i < 6; i++) {
        rendererUnique2.uniqueValueInfos.push({
          // 指定字段下的要素值，具有此值的要素将使用给定的符号可视化
          value: i,
          // 匹配到该值后的样式
          // M3D专题图仅支持SimpleFillSymbol符号
          symbol: new zondy.symbol.SimpleFillSymbol({
            // 填充颜色
            color: new zondy.Color(100, 240, 240, 1)
          })
        });
      }
    }

    //添加M3D专题图
    function addM3DThemeLayer() {
      layer = new zondy.layer.IGSSceneLayer({
        url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/武汉建筑轮廓白模/SceneServer'
      });
      map.add(layer);
      // 图层加载完毕
      layer.on("layerview-created", function (result) {
        // 获取子图层
        const sublayer = layer.scenes[0].findSublayerById('0');
        // 跳转到模型位置
        sceneView.goTo({
          layer: sublayer
        })
        // 更改renderer
        changeRenderer(1);
      });
    }

    // 更改renderer
    function changeRenderer(styleValue) {
      // 获取子图层
      const sublayer = layer.scenes[0].findSublayerById('0');
      if (!sublayer) {
        return
      }
      // 跳转到模型位置
      switch (styleValue) {
        case 1:
          sublayer.renderer = rendererUnique1
          break;
        case 2:
          sublayer.renderer = rendererUnique2
          break;
        case 0:
        default:
          sublayer.renderer = null
          break;
      }
    }

    //初始化示例UI操作
    function initUI() {
      layui.use(function () {
        var form = layui.form;
        //监听选择框
        form.on("select(styleValue)", function (data) {
          // 更改renderer
          changeRenderer(Number(data.value))
        });
      })
    }

    //初始化三维球体
    function initViewer() {
      //初始化图层管理容器
      map = new zondy.Map();
      //初始化地图视图对象
      sceneView = new zondy.cesium.SceneView({
        //视图id
        viewId: "mapgis-3d-viewer",
        //图层管理容器
        map: map
      });
      //获取视图对象
      viewer = sceneView.getInnerView();
    }

    //地图初始化函数
    function init() {
      //初始化三维球体
      initViewer();
      //创建切换Cesium版本的按钮
      createChangeTab()
      //设置专题图参数1
      setRender1();
      //设置专题图参数2
      setRender2();
      //添加M3D专题图
      addM3DThemeLayer();
      //初始化示例UI操作
      initUI();
    }
  </script>
</head>

<body onload="init()">
  <div id="mapgis-3d-viewer"></div>
  <div class="layui-panel layui-panel-right">
    <form class="layui-form" action="">
      <div class="layui-form-item">
        <label class="layui-form-label">渲染样式</label>
        <div class="layui-input-block" style="width: 180px">
          <select name="styleValue" lay-verify="required" lay-filter="styleValue">
            <option value="0">默认样式</option>
            <option value="1" selected>渲染样式一</option>
            <option value="2">渲染样式二</option>
          </select>
        </div>
      </div>
    </form>
  </div>
</body>
</body>

</html>
```
