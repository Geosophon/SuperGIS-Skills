# common/example/plot/basePlot/text-symbol.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/plot/basePlot/text-symbol.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>文本符号</title>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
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
      href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/graphic.css"
    />
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类

      let map, view, graphicsLayer, textSymbol
      const { IGSTileLayer, GraphicsLayer } = zondy.layer
      const { Map, Feature, Color } = zondy
      const { Point } = zondy.geometry
      const { TextSymbol, Font } = zondy.symbol
      // 取得jquery对象
      let $ = layui.$
      // 颜色管理器对象
      let colorpicker = layui.colorpicker

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 添加瓦片图层
        addIGSTileLayer()
        // 添加标绘图层
        addGraphicsLayer()
        // 添加几何要素
        addFeature()
        // 初始化示例UI
        initUI()
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
        // 设置图元检测
        initHitTest()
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
        })
      }

      // 添加标绘图层
      function addGraphicsLayer() {
        // 创建Graphics图层对象
        graphicsLayer = new GraphicsLayer({
          graphics: []
        })
        // 添加图层对象到地图文档中
        map.add(graphicsLayer)
      }

      // 添加几何要素
      function addFeature() {
        textSymbol = new TextSymbol({
          // 文本内容
          text: 'MapGIS',
          // 设置文字光晕效果
          // 光晕颜色
          haloColor: new Color(255, 0, 0, 1),
          // 光晕大小
          haloSize: 10,
          // 设置填充颜色
          color: new Color(0, 0, 255, 1),
          // 设置字体
          font: new Font({
            size: 20
          })
        })
        // 创建几何要素
        const feature = new Feature({
          // 创建几何对象
          geometry: new Point({
            coordinates: [113.2, 30.5]
          }),
          // 设置几何样式
          symbol: textSymbol
        })
        // 添加要素
        graphicsLayer.add(feature)
      }

      // 初始化示例UI
      function initUI() {
        // 示例UI相关
        layui.use('colorpicker', function () {
          // 字体大小
          $('#text-size').bind('input propertychange', function () {
            textSymbol.font = new Font({
              size: clampNumberValue($('#text-size').val())
            })
          })
          // 文本内容
          $('#text-content').bind('input propertychange', function () {
            textSymbol.text = $('#text-content').val()
          })
          // 填充颜色
          colorpicker.render({
            elem: '#text-color',
            format: 'rgb',
            alpha: true,
            color: 'rgb(0,0,255)',
            done: function (color) {
              $('#text-color-input').val(color)
              textSymbol.color = Color.fromColor(color)
            }
          })
          // 光晕颜色
          colorpicker.render({
            elem: '#halo-color',
            format: 'rgb',
            alpha: true,
            color: 'rgb(255,0,0)',
            done: function (color) {
              $('#halo-color-input').val(color)
              textSymbol.haloColor = Color.fromColor(color)
            }
          })
          // 光晕大小
          $('#halo-size').bind('input propertychange', function () {
            textSymbol.haloSize = clampNumberValue($('#halo-size').val())
          })
        })
      }

      // 设置图元检测
      function initHitTest() {
        view.on('click', function (event) {
          const result = view.hitTest({
            x: event.x,
            y: event.y
          })
          if (result.length > 0) {
            //这个时候展开编辑面板
            $('#editPanel').show()
          }
        })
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

  <body onload="init();">
    <!--  视图容器div  -->
    <div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
    <div class="layui-panel layui-panel-right" id="editPanel">
      <form class="layui-form" action="" lay-filter="example">
        <div class="sample-main-panel">
          <div class="layui-form-item">
            <label class="layui-form-label">字体颜色</label>
            <div
              class="layui-input-inline"
              style="width: 145px; margin-left: 10px"
            >
              <input
                disabled
                type="text"
                value="#0000ff"
                placeholder="字体颜色"
                class="layui-input"
                id="text-color-input"
              />
            </div>
            <div class="layui-inline">
              <div id="text-color"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">字体大小</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="text-size"
                value="20"
                type="text"
                name="title"
                lay-verify="title"
                autocomplete="off"
                placeholder="20"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">文本内容</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="text-content"
                value="MapGIS"
                type="text"
                name="title"
                lay-verify="title"
                autocomplete="off"
                placeholder="MapGIS"
                class="layui-input"
              />
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">光晕颜色</label>
            <div
              class="layui-input-inline"
              style="width: 145px; margin-left: 10px"
            >
              <input
                disabled
                type="text"
                value="#ff0000"
                placeholder="光晕颜色"
                class="layui-input"
                id="halo-color-input"
              />
            </div>
            <div class="layui-inline">
              <div id="halo-color"></div>
            </div>
          </div>
          <div class="layui-form-item">
            <label class="layui-form-label">光晕大小</label>
            <div class="layui-input-block" style="width: 183px">
              <input
                id="halo-size"
                value="10"
                type="text"
                name="title"
                lay-verify="title"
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
        </div>
      </form>
    </div>
  </body>
</html>
```
