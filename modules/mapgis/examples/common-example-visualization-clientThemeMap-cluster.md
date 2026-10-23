# common/example/visualization/clientThemeMap/cluster.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/clientThemeMap/cluster.htm`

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
    <title>聚合专题图</title>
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
      // 点、线、区要素图层
      let layerOfPoint, layerOfLine, layerOfRegion
      // 样式颜色是否随机的标识
      let isRandom = false
      // 当前加载图层的类型
      let currentLayerType = 'IGSFeature'
      // 获取构造函数
      const { renderer, Map, Color } = zondy
      const { SimpleRenderer, ClusterRenderer } = renderer
      const {
        SimpleMarkerSymbol,
        SimpleLineSymbol,
        SimpleFillSymbol,
        TextSymbol
      } = zondy.symbol
      const { GeoJSONLayer, IGSFeatureLayer, WFSLayer } = zondy.layer

      //获取点renderer
      function getRendererOfPoint() {
        // 聚合专题图
        return new ClusterRenderer({
          // 聚类参数
          clusterInfos: [
            // 聚类分段2
            {
              // 最小聚类数量
              minValue: 1,
              // 最大聚类数量
              maxValue: 6,
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'A组|聚合' + $cluster_count + '个'"
              },
              labelSymbol: new TextSymbol({
                // 文字颜色
                color: '#000000',
                // 文字大小
                font: {
                  size: 15
                },
                haloColor: '#ffffff',
                haloSize: 3
              }),
              // 聚类符号样式
              symbol: new SimpleMarkerSymbol({
                // 符号颜色
                color: randomColor(),
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(241, 211, 87, 0.6)',
                  // 外边线宽度
                  width: 5
                }
              })
            },
            // 聚类分段3
            {
              // 最小聚类数量
              minValue: 6,
              // 最大聚类数量
              maxValue: 30,
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'A组|聚合' + $cluster_count + '个'"
              },
              labelSymbol: new TextSymbol({
                // 文字颜色
                color: '#000000',
                // 文字大小
                font: {
                  size: 15,
                  family: 'SimHei'
                },
                haloColor: '#ffffff',
                haloSize: 3
              }),
              // 聚类符号样式
              symbol: new SimpleMarkerSymbol({
                // 符号颜色
                color: randomColor(),
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(241, 211, 87, 0.6)',
                  // 外边线宽度
                  width: 5
                }
              })
            }
          ],
          isHoverShowBound: true,
          defaultLabelSymbol: new TextSymbol({
            // 文字颜色
            color: '#000000',
            // 文字大小
            font: {
              size: 15,
              family: 'SimHei'
            },
            haloColor: '#ffffff',
            haloSize: 3
          }),
          defaultSymbol: new SimpleMarkerSymbol({
            // 符号颜色
            color: 'rgba(240, 194, 12, 0.6)',
            // 符号大小
            size: 30,
            // 符号外边线样式
            outline: {
              // 外边线颜色
              color: 'rgba(241, 211, 87, 0.6)',
              // 外边线宽度
              width: 5
            }
          }),
          defaultLabelExpressionInfo: {
            expression: "'A组|聚合' + $cluster_count + '个'"
          }
        })
      }

      //获取线renderer
      function getRendererOfLine() {
        return new SimpleRenderer({
          symbol: new SimpleLineSymbol({
            //线符号颜色
            color: isRandom ? randomColor() : '#F17D30',
            width: 2
          })
        })
      }

      //获取区renderer
      function getRendererOfRegion() {
        return new SimpleRenderer({
          symbol: new SimpleFillSymbol({
            color: isRandom ? randomColor() : '#2578B499',
            outline: new SimpleLineSymbol({
              color: isRandom ? randomColor() : '#2578B4',
              width: 1
            })
          })
        })
      }

      // GeoJSONLayer点要素
      function addGeoJSONLayerOfPoint() {
        const renderer = getRendererOfPoint()
        layerOfPoint = new GeoJSONLayer({
          url: 'http://YOUR_MAPGIS_HOST:8200/Vector/json/地级市.json',
          renderer: renderer
        })
        //加载图层
        map.add(layerOfPoint)
        // 图层加载完毕
        layerOfPoint.on('layerview-created', function (result) {
          view.goTo({
            layer: result.layer
          })
          console.log('点加载完毕:', result.layer)
        })
      }

      // GeoJSONLayer线要素
      function addGeoJSONLayerOfLine() {
        const renderer = getRendererOfLine()
        layerOfLine = new GeoJSONLayer({
          url: 'http://YOUR_MAPGIS_HOST:8200/Vector/json/高速公路.json',
          renderer: renderer
        })
        //加载图层
        map.add(layerOfLine)
      }

      // GeoJSONLayer区要素
      function addGeoJSONLayerOfRegion() {
        const renderer = getRendererOfRegion()
        layerOfRegion = new GeoJSONLayer({
          url: 'http://YOUR_MAPGIS_HOST:8200/Vector/json/湖北省市级区划.json',
          renderer: renderer
        })
        //加载图层
        map.add(layerOfRegion)
      }

      // IGSFeature点要素
      function addIGSFeatureLayerOfPoint() {
        const renderer = getRendererOfPoint()
        // 分段1图层
        layerOfPoint = new IGSFeatureLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer',
          sublayerId: '1-0',
          renderer: renderer
        })
        //加载图层
        map.add(layerOfPoint)
        // 图层加载完毕
        layerOfPoint.on('layerview-created', function (result) {
          view.goTo({
            layer: result.layer
          })
          console.log('点加载完毕:', result.layer)
        })
      }

      // IGSFeature线要素
      function addIGSFeatureLayerOfLine() {
        const renderer = getRendererOfLine()
        layerOfLine = new IGSFeatureLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer',
          sublayerId: '2-23',
          renderer: renderer
        })
        //加载图层
        map.add(layerOfLine)
      }

      // IGSFeature区要素
      function addIGSFeatureLayerOfRegion() {
        const renderer = getRendererOfRegion()
        layerOfRegion = new IGSFeatureLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer',
          sublayerId: '0',
          renderer: renderer
        })
        //加载图层
        map.add(layerOfRegion)
      }

      // WFS点要素
      function addWFSLayerOfPoint() {
        const renderer = getRendererOfPoint()
        layerOfPoint = new WFSLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/WFSServer',
          sublayerId: 'Map_湖北省4326:t70',
          opacity: 1,
          renderer: renderer
        })
        //加载图层
        map.add(layerOfPoint)
        // 图层加载完毕
        layerOfPoint.on('layerview-created', function (result) {
          view.goTo({
            layer: result.layer
          })
          console.log('点加载完毕:', result.layer)
        })
      }

      // WFS线要素
      function addWFSLayerOfLine() {
        const renderer = getRendererOfLine()
        layerOfLine = new WFSLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/WFSServer',
          sublayerId: 'Map_湖北省4326:t36',
          opacity: 1,
          renderer: renderer
        })
        //加载图层
        map.add(layerOfLine)
      }

      // WFS区要素
      function addWFSLayerOfRegion() {
        const renderer = getRendererOfRegion()
        layerOfRegion = new WFSLayer({
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/WFSServer',
          sublayerId: 'Map_湖北省4326:t0',
          opacity: 1,
          renderer: renderer
        })
        //加载图层
        map.add(layerOfRegion)
      }

      // GeoJSON点、线、区要素
      function addGeoJSONLayer(featureType = 'all') {
        switch (featureType) {
          case 'region':
            addGeoJSONLayerOfRegion()
            break
          case 'line':
            addGeoJSONLayerOfLine()
            break
          case 'point':
            addGeoJSONLayerOfPoint()
            break
          case 'all':
          default:
            addGeoJSONLayerOfRegion()
            addGeoJSONLayerOfLine()
            addGeoJSONLayerOfPoint()
            break
        }
      }

      // IGSFeature点、线、区要素
      function addIGSFeatureLayer(featureType = 'all') {
        switch (featureType) {
          case 'region':
            addIGSFeatureLayerOfRegion()
            break
          case 'line':
            addIGSFeatureLayerOfLine()
            break
          case 'point':
            addIGSFeatureLayerOfPoint()
            break
          case 'all':
          default:
            addIGSFeatureLayerOfRegion()
            addIGSFeatureLayerOfLine()
            addIGSFeatureLayerOfPoint()
            break
        }
      }

      // WFS点、线、区要素
      function addWFSLayer(featureType = 'all') {
        switch (featureType) {
          case 'region':
            addWFSLayerOfRegion()
            break
          case 'line':
            addWFSLayerOfLine()
            break
          case 'point':
            addWFSLayerOfPoint()
            break
          case 'all':
          default:
            addWFSLayerOfRegion()
            addWFSLayerOfLine()
            addWFSLayerOfPoint()
            break
        }
      }

      // 通过type加载图层
      function addLayer(featureType = 'all') {
        switch (currentLayerType) {
          case 'IGSFeature':
            addIGSFeatureLayer(featureType)
            break
          case 'WFS':
            addWFSLayer(featureType)
            break
          case 'GeoJSON':
            addGeoJSONLayer(featureType)
            break
          default:
            break
        }
      }

      // 切换点要素专题图样式
      function changeStyleOfPoint() {
        layerOfPoint.renderer.symbol.outline = new SimpleLineSymbol({
          //线符号颜色
          color: randomColor(),
          //线宽
          width: 4
        })
      }

      // 切换线要素专题图样式
      function changeStyleOfLine() {
        isRandom = true
        layerOfLine.renderer.symbol.color = randomColor()
      }

      // 切换区要素专题图样式
      function changeStyleOfRegion() {
        layerOfRegion.renderer.symbol.color = randomColor()
      }

      // 销毁多个图层
      function removeAllLayer() {
        map.removeMany([layerOfPoint, layerOfLine, layerOfRegion])
      }

      // 随机颜色值
      function randomColor() {
        return new zondy.Color(
          parseInt(Math.random() * 255),
          parseInt(Math.random() * 255),
          parseInt(Math.random() * 255),
          0.6
        )
      }

      //初始化三维球体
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
          form.on('select(layerType)', function (data) {
            isRandom = false
            currentLayerType = data.value
            // 矢量瓦片图层没有点切换样式
            if (currentLayerType === 'IGSVectorTile') {
              document.getElementById('button-point').style.display = 'none'
            } else {
              document.getElementById('button-point').style.display =
                'inline-block'
            }
            // 销毁多个图层
            removeAllLayer()
            // 加载图层
            addLayer()
          })
        })
      }

      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        //添加专题图
        addIGSFeatureLayer()
        // 初始化UI操作
        initUI()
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
          <label class="layui-form-label">加载方式</label>
          <div class="layui-input-block layui-input-block-select">
            <select id="layerType" name="layerType" lay-filter="layerType">
              <option value="IGSFeature">IGSFeature</option>
              <option value="WFS">WFS</option>
              <option value="GeoJSON">GeoJSON</option>
            </select>
          </div>
        </div>
        <div class="layui-form-item change-feature-item">
          <label class="layui-form-label">切换要素样式</label>
          <div class="layui-input-block">
            <button
              type="button"
              class="layui-btn layui-btn-normal"
              id="button-point"
              onclick="changeStyleOfPoint()"
            >
              点
            </button>
            <button
              type="button"
              class="layui-btn layui-btn-normal"
              onclick="changeStyleOfLine()"
            >
              线
            </button>
            <button
              type="button"
              class="layui-btn layui-btn-normal"
              onclick="changeStyleOfRegion()"
            >
              区
            </button>
          </div>
        </div>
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
