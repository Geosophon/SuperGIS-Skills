# common/example/visualization/clientThemeMap/breaks-normalize.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/clientThemeMap/breaks-normalize.htm`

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
    <title>分段专题图-归一化</title>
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
    <script>
      'use strict'
      // 定义三维视图的主要类
      let map, view
      // 区要素图层
      let layerOfRegion
      // 获取构造函数
      const { renderer, Map, Color, layer } = zondy
      const { ClassBreakRenderer, RandomRenderer } = renderer
      const {
        SimpleLineSymbol,
        SimpleFillSymbol,
        PolygonSymbol3D,
        ExtrudeSymbol3DLayer,
        ColorMaterial
      } = zondy.symbol
      const { IGSFeatureLayer } = layer
      // 初始化归一化类型
      let normalizationType = 'field'
      // 当是三维引擎时，根据计算结果设置不同抬高高度
      const raiseHeight = 10000

      // 根据引擎类型获取不同符号，Cesium引擎获取三维符号，其他二维引擎，获取二维符号
      function getSymbol(color, raiseHeight) {
        if (window.viewType === 'cesium') {
          // 三维符号
          return new PolygonSymbol3D({
            symbolLayers: [
              // 创建一个三维拉伸区符号突出
              new ExtrudeSymbol3DLayer({
                // 覆盖物颜色
                material: new ColorMaterial({
                  color: color
                }),
                // 拉伸高度
                size: raiseHeight
              })
            ]
          })
        } else {
          // 二维符号
          return new SimpleFillSymbol({
            // 填充符号颜色
            color: color,
            // 外边线样式
            outline: new SimpleLineSymbol({
              // 线符号颜色
              color: new Color(0, 0, 0, 1),
              // 线宽
              width: 1
            })
          })
        }
      }

      // 获取分段专题图
      function getClassBreakRenderer(normalizationType, raiseHeight) {
        let rendererOptions
        if (normalizationType === 'field') {
          rendererOptions = {
            // 字段名
            field: 'GDP2016',
            // 归一化的类型。目前支持'field'，'log'，'percent-of-total'三种类型。field可以参考normalizationField的说明。normalizationTotal可以参考normalizationTotal的说明。log归一会对数据值进行log10处理。
            normalizationType: 'field',
            // 归一化的字段，当normalizationType设置为'field'时生效，将数据值除以归一化的字段所表示的属性值作为分段的依据。例如，要素上有面积和人口两个字段，设置normalizationField为'面积'，field设置为'人口'，即可计算出人口密度数据。
            normalizationField: 'GDP2015',
            // 默认符号
            defaultSymbol: getSymbol(new Color(249, 210, 35, 1), 0),
            // 分段专题图字段样式
            classBreakInfos: [
              {
                // 分段最大值
                maxValue: 0.9,
                // 分段最小值
                minValue: 0.8,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(249, 210, 35, 1), raiseHeight)
              },
              {
                // 分段最大值
                maxValue: 1.0,
                // 分段最小值
                minValue: 0.9,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 154, 22, 1), raiseHeight * 2)
              },
              {
                // 分段最大值
                maxValue: 1.1,
                // 分段最小值
                minValue: 1.0,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 101, 10, 1), raiseHeight * 3)
              },
              {
                // 分段最大值
                maxValue: 1.2,
                // 分段最小值
                minValue: 1.1,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 72, 4, 1), raiseHeight * 4)
              },
              {
                // 分段最大值
                maxValue: 10.0,
                // 分段最小值
                minValue: 1.2,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(255, 56, 1, 1), raiseHeight * 5)
              }
            ]
          }
        } else if (normalizationType === 'log') {
          rendererOptions = {
            // 字段名
            field: 'GDP2016',
            // 归一化的类型。目前支持'field'，'log'，'percent-of-total'三种类型。field可以参考normalizationField的说明。normalizationTotal可以参考normalizationTotal的说明。log归一会对数据值进行log10处理。
            normalizationType: 'log',
            // 默认符号
            defaultSymbol: getSymbol(new Color(249, 210, 35, 1), 0),
            // 分段专题图字段样式
            classBreakInfos: [
              {
                // 分段最大值
                maxValue: 0.6,
                // 分段最小值
                minValue: 0,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(249, 210, 35, 1), raiseHeight)
              },
              {
                // 分段最大值
                maxValue: 1.5,
                // 分段最小值
                minValue: 0.6,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 154, 22, 1), raiseHeight * 2)
              },
              {
                // 分段最大值
                maxValue: 2.0,
                // 分段最小值
                minValue: 1.5,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 101, 10, 1), raiseHeight * 3)
              },
              {
                // 分段最大值
                maxValue: 2.5,
                // 分段最小值
                minValue: 2.0,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 72, 4, 1), raiseHeight * 4)
              },
              {
                // 分段最大值
                maxValue: 5,
                // 分段最小值
                minValue: 2.5,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(255, 56, 1, 1), raiseHeight * 5)
              }
            ]
          }
        } else {
          rendererOptions = {
            // 字段名
            field: 'GDP2016',
            // 归一化的类型。目前支持'field'，'log'，'percent-of-total'三种类型。field可以参考normalizationField的说明。normalizationTotal可以参考normalizationTotal的说明。log归一会对数据值进行log10处理。
            normalizationType: 'percent-of-total',
            // 总和归一化，总和值根据要素GDP2016字段值累加得出。
            normalizationTotal: 2932.8399999999997,
            // 默认符号
            defaultSymbol: getSymbol(new Color(249, 210, 35, 1), 0),
            // 分段专题图字段样式
            classBreakInfos: [
              {
                // 分段最大值
                maxValue: 2,
                // 分段最小值
                minValue: 0,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(249, 210, 35, 1), raiseHeight)
              },
              {
                // 分段最大值
                maxValue: 4,
                // 分段最小值
                minValue: 2,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 154, 22, 1), raiseHeight * 2)
              },
              {
                // 分段最大值
                maxValue: 6,
                // 分段最小值
                minValue: 4,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 101, 10, 1), raiseHeight * 3)
              },
              {
                // 分段最大值
                maxValue: 10,
                // 分段最小值
                minValue: 6,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(248, 72, 4, 1), raiseHeight * 4)
              },
              {
                // 分段最大值
                maxValue: 50,
                // 分段最小值
                minValue: 10,
                // 匹配到该值后的样式
                symbol: getSymbol(new Color(255, 56, 1, 1), raiseHeight * 5)
              }
            ]
          }
        }
        return new ClassBreakRenderer(rendererOptions)
      }

      // IGSFeature区要素
      function addIGSFeatureLayerOfRegion() {
        // 添加区要素图层
        layerOfRegion = new IGSFeatureLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer',
          // 子图层ID
          sublayerId: '0',
          // 设置渲染器
          renderer: getClassBreakRenderer(normalizationType, raiseHeight)
        })
        //加载图层
        map.add(layerOfRegion)
      }

      //初始化视图
      function initViewer() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
      }

      //初始化示例UI操作
      function initUI() {
        layui.use(function () {
          var layer = layui.layer,
            $ = layui.jquery,
            form = layui.form

          //切换加载类型
          form.on('select(normalizationType)', function (data) {
            const currentLayerType = data.value
            normalizationType = currentLayerType
            layerOfRegion.renderer = getClassBreakRenderer(
              normalizationType,
              raiseHeight
            )
          })
        })
      }

      //地图初始化函数
      function init() {
        // 初始化ui
        initUI()
        //初始化三维球体
        initViewer()
        //添加专题图
        addIGSFeatureLayerOfRegion()
      }
    </script>
  </head>

  <body onload="init()">
    <div
      id="mapgis-viewer"
      style="position: absolute; width: 100%; height: 100%"
    ></div>
    <div class="layui-panel layui-panel-right">
      <form class="layui-form" action="">
        <div class="layui-form-item">
          <label class="layui-form-label">归一化方式</label>
          <div class="layui-input-block layui-input-block-select">
            <select
              id="normalizationType"
              name="normalizationType"
              lay-filter="normalizationType"
            >
              <option value="field">字段</option>
              <option value="percent-of-total">总和</option>
              <option value="log">log</option>
            </select>
          </div>
        </div>
      </form>
    </div>
  </body>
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
</html>
```
