# cesium/example/layer/featureLayer/mapgis-feature-elevation.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/layer/featureLayer/mapgis-feature-elevation.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>MapGIS要素服务-设置高程模式</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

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
        sceneView,
        featureLayerPoint,
        featureLayerLine,
        featureLayerPolygon,
        igsTileLayer
      // 获取构造函数
      const {
        Map,
        layer,
        Feature,
        Color,
        renderer,
        ElevationInfo
      } = zondy
      const { IGSFeatureLayer, IGSTileLayer } = layer
      const { SimpleLineSymbol, SimpleFillSymbol, SimpleMarkerSymbol } = zondy.symbol
      const { SimpleRenderer, UniqueValueRenderer } = renderer
      const { ElevationMode } = zondy.enum
      const { SceneView } = zondy.cesium

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        //创建切换Cesium版本的按钮
        createChangeTab()
        // 蓝黑版深色地图
        addBlueImage()
        // 添加要素图层
        setTimeout(function () {
          addIGSFeatureLayer()
        }, 1000)
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        sceneView = new SceneView({
          // 视图id
          viewId: 'mapgis-3d-viewer',
          // 图层管理容器
          map: map
        })
      }

      // 蓝黑版深色地图
      function addBlueImage() {
        let blueImage = new zondy.cesium.UrlTemplateImageryProvider({
          url: 'https://map.geoq.cn/arcgis/rest/services/ChinaOnlineStreetPurplishBlue/MapServer/tile/{z}/{y}/{x}',
          tilingScheme: new Cesium.WebMercatorTilingScheme(),
          maximumLevel: 18
        })
        const viewer = sceneView.getInnerView()
        viewer.imageryLayers.addImageryProvider(blueImage)
      }

      // 添加要素图层
      function addIGSFeatureLayer() {
        // 创建区要素图层
        // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/IGSFeatureLayer.html
        featureLayerPolygon = new IGSFeatureLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer',
          // 指定图层id
          sublayerId: '0',
          // 设置高度模式为贴地模式
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/ElevationInfo.html
          elevationInfo: new ElevationInfo({
            mode: ElevationMode.OnTheGround
          }),
          // 设置渲染样式-单值专题图
          // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/UniqueValueRenderer.html
          renderer: new UniqueValueRenderer({
            // 分段字段名
            field: 'NAME',
            // 默认符号样式
            // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/SimpleFillSymbol.html
            defaultSymbol: new SimpleFillSymbol({
              // 填充颜色
              color: '#78B3DE99',
              // 外边线样式
              // 参考API: http://YOUR_MAPGIS_HOST:8086/static/modules/common/api/common-mapgis/SimpleLineSymbol.html
              outline: new SimpleLineSymbol({
                // 外边线样式
                color: '#78B3DE',
                // 外边线宽度
                width: 2
              })
            }),
            // 单值信息
            uniqueValueInfos: [
              {
                value: '襄阳市',
                symbol: new SimpleFillSymbol({
                  color: '#78B3DE99',
                  outline: {
                    color: '#78B3DE',
                    width: 2.0
                  }
                })
              },
              {
                value: '武汉市',
                symbol: new SimpleFillSymbol({
                  color: '#2578B499',
                  outline: {
                    color: '#2578B4',
                    width: 2.0
                  }
                })
              },
              {
                value: '黄冈市',
                symbol: new SimpleFillSymbol({
                  color: '#6A3D9B99',
                  outline: {
                    color: '#6A3D9B',
                    width: 2.0
                  }
                })
              },
              {
                value: '黄石市',
                symbol: new SimpleFillSymbol({
                  color: '#9FC5DA99',
                  outline: {
                    color: '#9FC5DA',
                    width: 2.0
                  }
                })
              },
              {
                value: '宜昌市',
                symbol: new SimpleFillSymbol({
                  color: '#82F7FE99',
                  outline: {
                    color: '#82F7FE',
                    width: 2.0
                  }
                })
              },
              {
                value: '孝感市',
                symbol: new SimpleFillSymbol({
                  color: '#8287F799',
                  outline: {
                    color: '#8287F7',
                    width: 2.0
                  }
                })
              },
              {
                value: '十堰市',
                symbol: new SimpleFillSymbol({
                  color: '#4CA12E99',
                  outline: {
                    color: '#4CA12E',
                    width: 2.0
                  }
                })
              },
              {
                value: '荆州市',
                symbol: new SimpleFillSymbol({
                  color: '#B2DF8A99',
                  outline: {
                    color: '#B2DF8A',
                    width: 2.0
                  }
                })
              },
              {
                value: '荆门市',
                symbol: new SimpleFillSymbol({
                  color: '#F17D3099',
                  outline: {
                    color: '#F17D30',
                    width: 2.0
                  }
                })
              },
              {
                value: '天门市',
                symbol: new SimpleFillSymbol({
                  color: '#E4432D99',
                  outline: {
                    color: '#E4432D',
                    width: 2.0
                  }
                })
              },
              {
                value: '仙桃市',
                symbol: new SimpleFillSymbol({
                  color: '#F2999899',
                  outline: {
                    color: '#F29998',
                    width: 2.0
                  }
                })
              },
              {
                value: '咸宁市',
                symbol: new SimpleFillSymbol({
                  color: '#F8BF6F99',
                  outline: {
                    color: '#F8BF6F',
                    width: 2.0
                  }
                })
              },
              {
                value: '潜江市',
                symbol: new SimpleFillSymbol({
                  color: '#A6CEE399',
                  outline: {
                    color: '#A6CEE3',
                    width: 2.0
                  }
                })
              },
              {
                value: '鄂州市',
                symbol: new SimpleFillSymbol({
                  color: '#CAB2D799',
                  outline: {
                    color: '#CAB2D7',
                    width: 2.0
                  }
                })
              },
              {
                value: '随州市',
                symbol: new SimpleFillSymbol({
                  color: '#ABB71999',
                  outline: {
                    color: '#ABB719',
                    width: 2.0
                  }
                })
              },
              {
                value: '恩施市',
                symbol: new SimpleFillSymbol({
                  color: '#F2225F99',
                  outline: {
                    color: '#F2225F',
                    width: 2.0
                  }
                })
              },
              {
                value: '神农架林区',
                symbol: new SimpleFillSymbol({
                  color: '#8E22FA99',
                  outline: {
                    color: '#8E22FA',
                    width: 2.0
                  }
                })
              }
            ]
          })
        })
        // 添加要素图层
        map.add(featureLayerPolygon)

        // 创建线要素图层
        featureLayerLine = new IGSFeatureLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer',
          // 指定图层id
          sublayerId: '2-5',
          // 设置高度模式为贴地模式
          elevationInfo: new ElevationInfo({
            mode: ElevationMode.OnTheGround
          }),
          // 设置渲染样式-统一专题图
          renderer: new SimpleRenderer({
            // 线样式
            symbol: new SimpleLineSymbol({
              // 外边线颜色
              color: new Color(1, 0, 255),
              // 外边线宽度
              width: 2
            })
          })
        })
        // 添加要素图层
        map.add(featureLayerLine)

        // 创建点要素图层
        featureLayerPoint = new IGSFeatureLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Map/湖北省4326/FeatureServer',
          // 指定图层id
          sublayerId: 5,
          // 设置高度模式为贴地模式
          elevationInfo: new ElevationInfo({
            mode: ElevationMode.OnTheGround
          }),
          // 设置渲染样式-统一专题图
          renderer: new SimpleRenderer({
            // 因为该数据的几何类型为区，因此设置区样式
            symbol: new SimpleMarkerSymbol({
              // 半径
              size: 20,
              // 填充颜色
              color: new Color(211, 112, 34),
              // 外边线样式
              outline: new SimpleLineSymbol({
                // 外边线颜色
                color: new Color(221, 0, 123),
                // 外边线宽度
                width: 2
              })
            })
          })
        })
        // 添加要素图层
        map.add(featureLayerPoint)
      }

      // 修改透明度
      function changeOpacity() {
        featureLayerPoint.opacity = Number(
          document.getElementById('opacity').value
        )
        featureLayerLine.opacity = Number(
          document.getElementById('opacity').value
        )
        featureLayerPolygon.opacity = Number(
          document.getElementById('opacity').value
        )
      }

      // 显示或隐藏图层
      function changeVisible() {
        featureLayerPoint.visible = !featureLayerPoint.visible
        featureLayerLine.visible = !featureLayerLine.visible
        featureLayerPolygon.visible = !featureLayerPolygon.visible
      }

      // 删除图层
      function deleteLayer() {
        map.remove(featureLayerPoint)
        map.remove(featureLayerLine)
        map.remove(featureLayerPolygon)
        featureLayerPoint = null
        featureLayerLine = null
        featureLayerPolygon = null
      }
    </script>
  </head>

  <body onload="init();">
    <div id="mapgis-3d-viewer" style="width: 100%; height: 100%"></div>
    <div style="position: absolute; top: 20px; right: 10px; z-index: 10000">
      <span>透明度:</span>
      <input
        id="opacity"
        onmousemove="changeOpacity()"
        type="range"
        min="0"
        max="1"
        step="0.01"
        value="1"
      />
    </div>
    <button
      style="position: absolute; top: 60px; right: 10px; z-index: 10000"
      onclick="changeVisible()"
    >
      显示或隐藏图层
    </button>
    <button
      style="position: absolute; top: 60px; right: 126px; z-index: 10000"
      onclick="deleteLayer()"
    >
      删除图层
    </button>
    <button
      style="position: absolute; top: 60px; right: 203px; z-index: 10000"
      onclick="addIGSFeatureLayer()"
    >
      添加图层
    </button>
  </body>
</html>
```
