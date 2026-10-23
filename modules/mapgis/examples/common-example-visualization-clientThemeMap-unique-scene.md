# common/example/visualization/clientThemeMap/unique-scene.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/clientThemeMap/unique-scene.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>单值专题图-场景图层</title>
    <!--引入Cesium.js库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Cesium.js"></script>
    <!--cesium样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Widgets/widgets.css"/>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/MapGIS/css/mapgis.css"/>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      // 定义三维视图的主要类
      let map, view
      // 场景图层
      let layer
      // 获取构造函数
      const { Map, Color, renderer } = zondy
      const { SceneView } = zondy.cesium
      const { UniqueValueRenderer } = renderer
      const { SimpleFillSymbol } = zondy.symbol
      const { IGSSceneLayer } = zondy.layer

      // 获取单值专题图渲染器
      function getRenderer() {
        const renderer = new UniqueValueRenderer({
          // 专题图过滤字段名
          field: 'OID',
          // 单值专题图过滤条件数组
          uniqueValueInfos: []
        })
        for (let i = 0; i < 200; i++) {
          renderer.uniqueValueInfos.push({
            //单值过滤条件
            value: i,
            // 匹配到该值后的样式
            // M3D专题图仅支持SimpleFillSymbol符号
            symbol: new SimpleFillSymbol({
              // 填充颜色
              color: new Color(22, 11, 220, 1)
            })
          })
        }
        return renderer
      }

      // 添加场景图层
      function addSceneLayer() {
        layer = new IGSSceneLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/高级住所模型/SceneServer',
          // 设置场景初始化参数
          scenes: [
            {
              // 设置子图层初始化参数
              sublayers: [
                {
                  // 子图层id
                  id: '0',
                  // 设置专题图渲染器
                  renderer: getRenderer(),
                  // 子图层初始化参数
                  extensionOptions: {
                    // 开启自动跳转
                    autoReset: true
                  }
                }
              ]
            }
          ]
        })
        map.add(layer)
      }

      // 切换专题图样式
      function changeRenderer() {
        const renderer = new UniqueValueRenderer({
          // 专题图过滤字段名
          field: 'OID',
          // 单值专题图过滤条件数组
          uniqueValueInfos: []
        })
        for (let i = 0; i < 100; i++) {
          renderer.uniqueValueInfos.push({
            //单值过滤条件
            value: i,
            // 匹配到该值后的样式
            // M3D专题图仅支持SimpleFillSymbol符号
            symbol: new SimpleFillSymbol({
              // 填充颜色
              color: new Color(22, 111, 23, 1)
            })
          })
        }
        for (let i = 300; i < 400; i++) {
          renderer.uniqueValueInfos.push({
            //单值过滤条件
            value: i,
            // 匹配到该值后的样式
            // M3D专题图仅支持SimpleFillSymbol符号
            symbol: new SimpleFillSymbol({
              // 填充颜色
              color: new Color(113, 22, 113, 0.5)
            })
          })
        }
        layer.scenes[0].sublayers.getItemAt(0).renderer = renderer
      }

      //初始化球体
      function initViewer() {
        //初始化图层管理容器
        map = new Map()
        //初始化地图视图对象
        view = new SceneView({
          //视图id
          viewId: 'mapgis-viewer',
          //图层管理容器
          map: map
        })
      }

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        // 添加场景图层
        addSceneLayer()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
    <div class="layui-panel layui-panel-right" style="width: 166px">
      <form class="layui-form" action="">
        <button
          type="button"
          class="layui-btn layui-btn-normal"
          id="button-point"
          onclick="changeRenderer()"
        >
          切换专题图样式
        </button>
      </form>
    </div>
    <style type="text/css">
      .layui-panel-right {
        width: 345px;
        z-index: 999;
      }

      .change-feature-item {
        margin-top: 10px;
      }

      .layui-form-label {
        width: 86px;
      }
    </style>
  </body>
</html>
```
