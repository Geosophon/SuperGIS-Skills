# common/example/view/MapView-event/key-event.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/view/MapView-event/key-event.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>键盘事件</title>
    <!-- 引入地图引擎库 -->
    <script
      include="leaflet,mapboxgl"
      src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"
    ></script>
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
    <link
      rel="stylesheet"
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/analyse.css"
    />
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类

      let map, view
      const { IGSTileLayer, IGSFeatureLayer } = zondy.layer
      const { ViewEventType } = zondy.enum

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 添加瓦片图层
        addIGSTileLayer()
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new zondy.Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
      }

      // 添加瓦片图层
      function addIGSTileLayer() {
        const igsTileLayer = new IGSTileLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Tile/湖北省_4326_normal_3-10/TileServer'
        })
        map.add(igsTileLayer)
        igsTileLayer.on('layerview-created', (result) => {
          view.goTo({
            layer: result.layer
          })
          layer.msg(
            `<h4>操作说明</h4>1.点击按钮注册对应事件；<br>2.鼠标点击地图，回到视图中，再执行对应操作，如按下键盘某个键。`,
            { time: 5000 }
          )
        })
      }

      // 注册键盘按下事件
      function keyDownEvent() {
        let keyDownHandler = function (event) {
          console.log('key-down:', event)
          layer.msg(
            `<h4>键盘按下事件</h4>按下了<span style="font-weight:700;">${event.key}</span>键`,
            { time: 5000 }
          )
        }
        view.on('key-down', keyDownHandler)
      }

      // 注册键盘抬起事件
      function keyUpEvent() {
        let keyUpHandler = function (event) {
          console.log('key-up:', event)
          layer.msg(
            `<h4>键盘抬起事件</h4><span style="font-weight:700;">${event.key}</span>键被抬起`,
            { time: 5000 }
          )
        }
        view.on('key-up', keyUpHandler)
      }
    </script>
    <style>
      .layui-panel-right {
        position: absolute;
        top: 10px;
        right: 35px;
        color: #e1e1e1;
        background-color: rgb(44, 44, 44);
        border: none;
        padding: 10px;
        width: auto;
        z-index: 999;
      }
      .layui-btn-normal {
        margin: 5px !important;
      }
    </style>
  </head>

  <body onload="init();">
    <!--  视图容器div  -->
    <div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
    <div class="layui-panel layui-panel-right">
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-normal"
        onclick="keyDownEvent()"
      >
        注册键盘按下事件
      </button>
      <button
        type="button"
        class="layui-btn layui-btn-sm layui-btn-normal"
        onclick="keyUpEvent()"
      >
        注册键盘抬起事件
      </button>
    </div>
  </body>
</html>
```
