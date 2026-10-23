# common/example/visualization/clientThemeMap/cluster-divide.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/clientThemeMap/cluster-divide.htm`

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
    <title>聚合专题图（表达式）</title>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!-- 引入地图引擎库 -->
    <script
      include="engine:leaflet"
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
      const { renderer, symbol, Map, Color } = zondy
      const { SimpleRenderer, ClusterRenderer } = renderer
      const {
        SimpleMarkerSymbol,
        SimpleLineSymbol,
        SimpleFillSymbol,
        TextSymbol
      } = symbol
      const { GeoJSONLayer, IGSFeatureLayer, WFSLayer, WebTileLayer } =
        zondy.layer

      //获取点renderer
      function getRendererOfPoint() {
        // 聚合专题图
        return new ClusterRenderer({
          // 最小混合聚合数量。大于等于此值进行混合聚类，小于此值则优先以分组类型聚类。
          minHybridClusterCount: 50,
          // 聚类冲突策略
          deconflictionStrategy: 'static',
          // 根据表达式设置聚类的样式
          // 表达式内目前可以支持的默认参数
          // 1.$is_same_group 类型为布尔型，表示聚类簇内是否同组
          // 2.$cluster_count 类型为数值型，表示聚类簇数目
          valueExpression: `when(
            $feature.FID >=0 and  $feature.FID < 300 and $is_same_group, '类型1'
           $feature.FID >=300 and  $feature.FID < 700 and $is_same_group, '类型2',
           $feature.FID >=700 and  $feature.FID < 1000 and $is_same_group, '类型3',
           $feature.FID >=1000 and  $feature.FID < 1300 and $is_same_group, '类型4',
           $feature.FID >=1300 and $is_same_group, '类型5',
            !$is_same_group, '合并样式'
          , '未分类样式')`,
          // 聚类参数
          clusterInfos: [
            // 聚类分段2
            {
              value: '类型1',
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'A_' + $cluster_count"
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
                color: 'rgba(241, 211, 87, 0.6)',
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(240, 194, 12, 0.6)',
                  // 外边线宽度
                  width: 5
                }
              })
            },
            // 聚类分段3
            {
              value: '类型2',
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'B_' + $cluster_count"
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
                color: 'rgba(253, 156, 115, 0.6)',
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(241, 128, 23, 0.6)',
                  // 外边线宽度
                  width: 5
                }
              })
            },
            {
              value: '类型3',
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'C_' + $cluster_count"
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
                color: 'rgba(37,158,82,0.6)',
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(181,208,197,1)',
                  // 外边线宽度
                  width: 5
                }
              })
            },
            {
              value: '类型4',
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'D_' + $cluster_count"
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
                color: 'rgba(227,33,33,0.6)',
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(166,87,87, 0.6)',
                  // 外边线宽度
                  width: 5
                }
              })
            },
            {
              value: '类型5',
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'E_' + $cluster_count"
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
                color: 'rgba(178,149,202, 0.6)',
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(199,56,188 , 0.6)',
                  // 外边线宽度
                  width: 5
                }
              })
            },
            {
              value: '合并样式',
              // 聚类文字样式
              labelExpressionInfo: {
                expression: "'H_' + $cluster_count"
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
                color: 'rgba(140, 206, 226, 0.6)',
                // 符号大小
                size: 30,
                // 符号外边线样式
                outline: {
                  // 外边线颜色
                  color: 'rgba(57, 121, 204, 0.6)',
                  // 外边线宽度
                  width: 5
                }
              })
            }
          ],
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
            expression: "'M_' + $cluster_count"
          }
        })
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

      // IGSFeature点、线、区要素
      function addIGSFeatureLayer() {
        addIGSFeatureLayerOfPoint()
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

      // 添加天地图
      function addWebTileLayers() {
        // 创建瓦片图层
        const layer = new WebTileLayer({
          // 加载经纬度的影像地图
          url: 'http://t1.tianditu.com/DataServer?T=vec_w&x={col}&y={row}&l={level}',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken(),
          // 图层透明度
          opacity: 1
        })
        // 创建瓦片图层
        const layer2 = new WebTileLayer({
          // 加载经纬度的影像地图
          url: 'http://t1.tianditu.com/DataServer?T=cva_w&x={col}&y={row}&l={level}',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken(),
          // 图层透明度
          opacity: 1
        })
        map.addMany([layer, layer2])
      }

      //初始化视图
      function initViewer() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
      }

      //地图初始化函数
      function init() {
        //初始化三维球体
        initViewer()
        // 添加网络瓦片图层
        addWebTileLayers()
        //添加专题图
        addIGSFeatureLayer()
      }
    </script>
  </head>

  <body onload="init()">
    <div
      id="mapgis-viewer"
      style="position: absolute; width: 100%; height: 100%"
    ></div>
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
