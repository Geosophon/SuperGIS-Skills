# common/example/layers/tileLayer/web-tile-layer-tms.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/layers/tileLayer/web-tile-layer-tms.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>网络瓦片图层-百度栅格瓦片</title>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类

      let map,
        view,
        layer,
        layerOpacity = 1
      const { WebTileLayer, TileInfo } = zondy.layer
      const { Map, SpatialReference } = zondy
      const { Point, Extent } = zondy.geometry

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 初始化示例UI
        initUI()
        // 添加瓦片图层
        addLayer()
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
      }

      // 添加瓦片图层
      function addLayer() {
        // 如果layer存在，先删除图层
        if (layer) {
          deleteLayer()
        }
        // 构建参考系对象
        const spatialReference = new SpatialReference({
          wkid: 3857
        })

        // 构建tileInfo
        const maxLevel = 19
        const dpi = 96
        const lods = []
        for (let i = 0; i < maxLevel; i++) {
          lods.push({
            level: i,
            resolution: Math.pow(2, 18 - i),
            scale: (Math.pow(2, 18 - i) * dpi) / 0.0254
          })
        }
        layer = new WebTileLayer({
          // 加载经纬度的影像地图。目前
          url: 'http://api{s}.map.bdimg.com/customimage/tile?&udt=20180601&scale=1&x={col}&y={row}&z={level}&styles=midnight',
          // 天地图必须加token，且token名为tk
          tokenKey: 'ak',
          // token请在天地图官网申请
          tokenValue: '5ssIAkexwFSGMatjOF95gg3sjet3yxQ1',
          // 开启tms
          tileSliceType: 'tms',
          // 子域名。需要在url中增加{s}模板才能生效
          subDomains: ['1', '2'],
          // 指定坐标系
          spatialReference: spatialReference,
          // 网格划分信息
          tileInfo: new TileInfo({
            origin: {
              type: 'Point',
              coordinates: [0, 0],
              spatialReference: spatialReference
            },
            dpi: dpi,
            lods: lods,
            size: [256, 256],
            spatialReference: spatialReference
          }),
          // 数据范围
          extent: new Extent({
            xmin: 0,
            ymin: 0,
            xmax: 20037508.342789244,
            ymax: 20037508.342789244,
            spatialReference: spatialReference
          })
        })
        // 添加图层
        map.add(layer)
      }

      // 删除图层
      function deleteLayer() {
        map.remove(layer)
      }

      // 显隐图层
      function toggleLayer() {
        layer.visible = !layer.visible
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

  <body onload="init();">
    <!--  视图容器div  -->
    <div
      id="mapgis-viewer"
      style="position: absolute; width: 100%; height: 100%"
    ></div>
    <!--  示例UI  -->
    <div class="layui-panel layui-panel-right tile-layer-panel">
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
