# leaflet/example/layer/graphicsLayer/graphics-layer-hybrid.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/leaflet/example/layer/graphicsLayer/graphics-layer-hybrid.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>几何图层-混合开发</title>
    <!--该库集成了leaflet与MapGIS IGServer for JavaScript脚本库-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.css"/>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/leaflet/leaflet.js"></script>
    <!--plugin库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-leaflet-plugin.min.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css" />
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <!--css-->
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      const { Feature, Color } = Zondy
      const { Point, GeometryEngine, LineString, Polygon } = Zondy.Geometry
      const { IGSTileLayer, IGSFeatureLayer } = zondy.layer
      const { SimpleFillSymbol, SimpleMarkerSymbol, SimpleLineSymbol, PictureMarkerSymbol, TextSymbol, PictureFillSymbol } = zondy.symbol
      const { initializeCRS, initializeOptions, FeatureLayerUtil } = zondy.leaflet.util
      // 初始化示例
      function init() {
        // 添加图层
        addLayer()
      }

      // 添加图层
      function addLayer() {
        // 构造一个IGS瓦片图层对象
        const layer = new IGSTileLayer({
          // 服务基地址
          url: 'http://YOUR_MAPGIS_HOST:8089/igs/rest/services/Tile/湖北省_4326_normal_3-10/TileServer'
        })
        // 加载元数据
        layer.load().then(function () {
          // 构造Leaflet地图视图的初始化参数
          const crs = initializeCRS(layer)
          const mapViewOptions = {
            // 地图视图参考系
            crs: crs,
            // 初始化中心点
            center: [31.147781205532336,112.21905099757561],
            // 初始化级数
            zoom: 6
          }
          // 构造Leaflet地图视图对象
          const map = L.map('mapgis-viewer', mapViewOptions)
          // 构造Leaflet瓦片图层的初始化参数
          const layerOptions = initializeOptions(layer)
          // 添加Leaflet瓦片图层到地图视图中
          new zondy.leaflet.layer.IGSTileLayer(layer.url, layerOptions).addTo(map)
          // 构造Leaflet的要素图层
          const featureLayer = new zondy.leaflet.layer.FeatureLayer()
          // 将图层添加到Leaflet的地图视图中
          featureLayer.addTo(map)
          // 添加点要素
          addPointFeatures(featureLayer)
          // 添加线要素
          addLineFeatures(featureLayer)
          // 添加区要素
          addAreaFeatures(featureLayer)
        })
      }

      // 添加点要素
      function addPointFeatures(featureLayer) {
        // 添加圆点
        const feature1 = new Feature({
          geometry: new Point({
            coordinates: [111, 34]
          }),
          symbol: new SimpleMarkerSymbol({
            color: 'rgba(244,0,0,0.5)',
            outline: new SimpleLineSymbol({
              color: '#000000'
            })
          })
        })
        // 将要素转化为Leaflet几何对象
        const graphic1 = FeatureLayerUtil.convertFeature(feature1)
        // 绘制几何对象
        featureLayer.addLayer(graphic1)

        // 添加三角点
        const feature2 = new Feature({
          geometry: new Point({
            coordinates: [112, 34]
          }),
          symbol: new SimpleMarkerSymbol({
            color: 'rgba(0,0,255,0.5)',
            path: 'M300 300 L0 300 L150 0 L300 300',
            outline: new SimpleLineSymbol({
              color: 'rgba(0,255,0,0.3)',
              width: 4
            })
          })
        })
        // 将要素转化为Leaflet几何对象
        const graphic2 = FeatureLayerUtil.convertFeature(feature2)
        // 绘制几何对象
        featureLayer.addLayer(graphic2)

        // 添加图标点
        const feature3 = new Feature({
          geometry: new Point({
            coordinates: [113, 34]
          }),
          symbol: new PictureMarkerSymbol({
            // 图片源数据，支持Image、HTMLCanvasElement、SVGElement、Svg字符串、基础图像地址、相对路径等
            url: 'static/assets/logo/mapgis_logo_blue.png'
          })
        })
        // 将要素转化为Leaflet几何对象
        const graphic3 = FeatureLayerUtil.convertFeature(feature3)
        // 绘制几何对象
        featureLayer.addLayer(graphic3)

        // 添加文字
        const feature4 = new Feature({
          geometry: new Point({
            coordinates: [114, 34]
          }),
          symbol: new TextSymbol({
            text: '文字',
            color: '#ffffff',
            font: {
              family: 'simHei',
              size: 30,
              decoration:'underline'
            },
            haloSize: 5,
            haloColor: '#cccccc'
          })
        })
        // 将要素转化为Leaflet几何对象
        const graphic4 = FeatureLayerUtil.convertFeature(feature4)
        console.log("graphic2:", graphic2)
        // 绘制几何对象
        featureLayer.addLayer(graphic4)
      }

      // 添线点要素
      function addLineFeatures(featureLayer) {
        // 纯色线
        const feature1 = new Feature({
          symbol: new SimpleLineSymbol({
            width: 2,
            color:'#3a85c6'
          }),
          geometry: {
            type: 'LineString',
            coordinates: [
              [111, 32.5],
              [114, 32.5]
            ]
          }
        })
        // 将要素转化为Leaflet几何对象
        const graphic1 = FeatureLayerUtil.convertFeature(feature1)
        // 绘制几何对象
        featureLayer.addLayer(graphic1)

        // 虚线
        const feature2 = new Feature({
          symbol: new SimpleLineSymbol({
            style: 'short-dash-dot-dot',
            width: 3
          }),
          geometry: {
            type: 'LineString',
            coordinates: [
              [111, 32.25],
              [114, 32.25]
            ]
          }
        })
        // 将要素转化为Leaflet几何对象
        const graphic2 = FeatureLayerUtil.convertFeature(feature2)
        // 绘制几何对象
        featureLayer.addLayer(graphic2)

        // 首尾图标线
        const feature3 = new Feature({
          symbol: new SimpleLineSymbol({
            width: 2,
            marker: {
              color: '#3a85c6',
              placement: 'begin-end',
              style: 'diamond'
            }
          }),
          geometry: {
            type: 'LineString',
            coordinates: [
              [111, 32],
              [114, 32]
            ]
          }
        })
        // 将要素转化为Leaflet几何对象
        const graphic3 = FeatureLayerUtil.convertFeature(feature3)
        // 绘制几何对象
        featureLayer.addLayer(graphic3)

        // 构造一个带三点弧段的线几何对象
        const line = new LineString({
          coordinates: [
            [111, 32.75],
            [111.5, 32.75],
            [112, 33.25],
            [112.5, 32.75],
            [114, 32.75]
          ]
        })
        // 通过几何中的三点弧段数据，构造离散后的几何对象
        const arcLine = GeometryEngine.getArcFromGeometry({
          // 几何对象
          geometry: line,
          // 弧段信息参数，必填项
          arcInfo: [
            {
              // 弧段在第几个环上
              "ringIndex": 0,
              // 弧段在该环的起始位置，位置从1开始
              "centerPointIndex": 2
            }
          ],
          // 弧段中点的数量
          numberOfPoints: 360
        })
        const feature4 = new Feature({
          symbol: new SimpleLineSymbol({
            width: 2
          }),
          geometry: arcLine
        })
        // 将要素转化为Leaflet几何对象
        const graphic4 = FeatureLayerUtil.convertFeature(feature4)
        // 绘制几何对象
        featureLayer.addLayer(graphic4)
      }

      // 添加区要素
      function addAreaFeatures(featureLayer) {
        // 纯色区
        const feature1 = new Feature({
          symbol: new SimpleFillSymbol({
            color: new Color(255, 0, 0, 0.3),
            outline: new SimpleLineSymbol({
              color: '#3a85c6',
              width: 3
            })
          }),
          geometry: {
            type: "Polygon",
            coordinates: [
              [
                [111, 31.5],
                [111, 31],
                [112, 31],
                [112, 31.5],
                [111, 31.5],
              ],
            ],
          },
        });
        // 将要素转化为Leaflet几何对象
        const graphic1 = FeatureLayerUtil.convertFeature(feature1)
        // 绘制几何对象
        featureLayer.addLayer(graphic1)

        // 填充区
        const feature2 = new Feature({
          symbol: new PictureFillSymbol({
            style:'cross',
            url: "http://YOUR_MAPGIS_HOST:8086/static/assets/logo/mapgis_logo_blue.png",
            width: 12,
            height: 12,
            xoffset:0,
            yoffset:0,
            color: "#ff0000",
            outline: {
              color: "#ff0000",
              width: 1,
            },
          }),
          geometry: {
            type: "Polygon",
            coordinates: [
              [
                [112.5, 31.5],
                [112.5, 31],
                [113.5, 31],
                [113.5, 31.5],
                [112.5, 31.5],
              ],
            ],
          },
        });
        // 将要素转化为Leaflet几何对象
        const graphic2 = FeatureLayerUtil.convertFeature(feature2)
        // 绘制几何对象
        featureLayer.addLayer(graphic2)

        // 构造一个带三点弧段的区几何对象
        const polygon = new Polygon({
          coordinates: [
            [
              [112.5, 30.5],
              [112.5, 30],
              [113.5, 30],
              [113.5, 30.5],
              [113.3, 30.5],
              [113.0, 30.8],
              [112.7, 30.5],
              [112.5, 30.5]
            ]
          ]
        })

        // 通过几何中的三点弧段数据，构造离散后的几何对象
        const polygonArc = GeometryEngine.getArcFromGeometry({
          // 几何对象
          geometry: polygon,
          // 弧段信息参数，必填项
          arcInfo: [
            {
              // 弧段在第几个环上
              "ringIndex": 0,
              // 弧段在该环的起始位置，位置从1开始
              "centerPointIndex": 5
            }
          ],
          // 弧段中点的数量
          numberOfPoints: 360
        })
        const feature3 = new Feature({
          symbol: new PictureFillSymbol({
            url: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAllJREFUOE99ks1LVGEUxp/nndHRIsH+gqCPTYGJkNyZwbkzgiD2sVAIjZAgosDImSFatHERhcncCYOwZaXWImohuYnpXifvQN8pZZtWGVFRQYu+x/fE3GZ0ZhLfzeF5zzk/zhdRfKG0ecCNOxMlvZoNp6JNs0l7rtzHgjAsY6NC4J5GIFYjP9Znk9nFaoA5ZPrzDTgxm3BSFYCwFe3jUv6F9vnmCAxqsjUXt/uqAcF0tIsiA27C6awAhCxTAE5T5JEGt5HyFcIpN2lPlweGrMgEwD4RHMwlnfGSj+F0pFeEk0IMU3CqYP3QV7Lx7KtSUDAdi1F0pqjn/tT62h8OZD4XNIMj5g4oxkhkFGWrFtyuaUS9c8j5WZxPvUKgkGyUVTTmJpxjHsAYbWtWefUUIgsgPwJohOCum3ROFgJCVtQCJF49Eyr2zw7aV70thCzzHIAmEUySuAZgyk04ew0rtktBP1h1teS8G7ebSgAbwAvFpbNafO8AjGn8Oq0YuATB/jVu47gHCKai3aTcFKCXwHUAhyWvHPr167UOC8CiBwino0dEpFlDnaHCZmp9XoijFDzztgN8gmDkf5h88QDeHNLmYwjqAGyH8KImhxX0WxBP8vR1+fXS+1WqebkMCFptHUp8PZryPZdwBlsut9TUfduwAGALtO4WqnXFAa9wyFvLAK8VK7JHiB43PtPv6QvmbtGYKmY8B7BzJVveiPa1VQAMy6hXrL3hxmf2LV9hyhwixQDYUfz7QMDW5Hgubt+pAPy7iUjGTcy0V/fbOtrZUKt/b7o/mJkv9/0FS9/oIgeLi6QAAAAASUVORK5CYII=",
            width: 20,
            height: 20,
            xoffset:0,
            yoffset:0,
            color: "#ff0000",
          }),
          geometry: polygonArc
        });
        // 将要素转化为Leaflet几何对象
        const graphic3 = FeatureLayerUtil.convertFeature(feature3)
        // 绘制几何对象
        featureLayer.addLayer(graphic3)
      }
    </script>
  </head>

  <body onload="init();">
    <div
      id="mapgis-viewer"
      style="position: absolute; display: flex; width: 100%; height: 100%"
    ></div>
  </body>
</html>
```
