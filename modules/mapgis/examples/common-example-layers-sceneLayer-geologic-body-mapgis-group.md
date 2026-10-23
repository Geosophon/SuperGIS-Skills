# common/example/layers/sceneLayer/geologic-body-mapgis-group.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/layers/sceneLayer/geologic-body-mapgis-group.htm`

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
    <title>MapGIS-场景服务(组图层)</title>
    <!--引入Cesium.js库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/cesium/Cesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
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
      let map, view, viewer, layer, layerOpacity

      const { Map } = zondy
      const { SceneView } = zondy.cesium
      const { IGSSceneLayer, WMTSLayer } = zondy.layer
      const { SubLayerType } = zondy.enum

      //地图初始化函数
      function init() {
        //初始化球体
        initViewer()
        // 初始化示例UI
        initUI()
        //加载数据
        addLayer()
      }

      //地图初始化函数
      function addLayer() {
        layer = new IGSSceneLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Scene/福田区白模-组图层-20/SceneServer',
          // 设置场景初始化参数
          scenes: [
            {
              // 设置子图层初始化参数
              sublayers: [
                {
                  // 子图层id
                  id: '0',
                  // 子图层
                  sublayers: [
                    {
                      // 子图层id
                      id: '0-0',
                    }
                  ]
                }
              ]
            }
          ]
        })
        // 设置视图跳转到第一个模型缓存子图层的位置
        layer.load().then((layer)=>{
          let isAutoReset = false
          for(let i = 0; i<layer.scenes.length; i++){
            for (let j = 0; j<layer.scenes[i].allSublayers.length; j++) {
              const sublayer = layer.scenes[i].allSublayers.items[j]
              if (sublayer.type === SubLayerType.IGSSceneSubM3DCache) {
                if(sublayer.extensionOptions) {
                  sublayer.extensionOptions.autoReset = true
                } else {
                  sublayer.extensionOptions = { autoReset: true }
                }
                isAutoReset = true
                break
              }
              if (isAutoReset) {
                break
              }
            }
          }
          map.add(layer)
        })
        // 图层加载完毕
        layer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
        })
      }

      // 删除图层
      function deleteLayer() {
        map.remove(layer)
      }

      // 显隐图层
      function toggleLayer() {
        layer.visible = !layer.visible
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
        //设置球体初始透明度
        viewer = view.getInnerView()
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          layui.slider.render({
            elem: '#moveStep',
            value: 100,
            min: 0,
            max: 100,
            step: 1,
            theme: 'rgb(21, 134, 238)',
            //自定义提示文本
            setTips: function (value) {
              layerOpacity = value / 100
              return value + '%'
            },
            change: function (value) {
              layer.opacity = layerOpacity
            }
          })
        })
      }
    </script>
  </head>

  <body onload="init()">
    <div
      id="mapgis-viewer"
      style="position: absolute; width: 100%; height: 100%"
    ></div>
    <!--  示例UI  -->
    <div class="layui-panel layui-panel-right scene-layer-panel">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label" style="width: 100px"
            >图层透明度</label
          >
          <div class="layui-input-block sample-slider" style="width: 160px">
            <div id="moveStep"></div>
          </div>
        </div>
        <div class="line"></div>
        <div class="layui-form-item">
          <button type="button" class="layui-btn" onclick="addLayer()">
            添加图层
          </button>
          <button
            type="button"
            class="layui-btn"
            onclick="deleteLayer()"
            style="margin-left: 6px"
          >
            删除图层
          </button>
          <button
            type="button"
            class="layui-btn"
            onclick="toggleLayer()"
            style="margin-left: 6px"
          >
            显隐图层
          </button>
        </div>
      </form>
    </div>
  </body>
</html>
```
