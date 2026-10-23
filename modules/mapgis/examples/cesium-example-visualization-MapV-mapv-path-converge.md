# cesium/example/visualization/MapV/mapv-path-converge.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/cesium/example/visualization/MapV/mapv-path-converge.htm`

## 页面

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>轨迹汇聚</title>
    <!--加载不同版本Cesium库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/loadCesium.js"></script>
    <!--引入mapv-->
    <script type="text/javascript" src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapv/mapv.min.js"></script>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-cesium-plugin.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>

    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css"/>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      'use strict'
      // 定义三维视图的主要类
      let viewer = null
      let sceneViewer = null
      let map = null

      function initMapVData() {
        let randomCount = 500

        let node_data = {
          0: {
            x: 108.154518,
            y: 36.643346
          },
          1: {
            x: 121.485124,
            y: 31.235317
          }
        }

        let edge_data = [
          {
            source: '1',
            target: '0'
          }
        ]

        let citys = [
          '北京',
          '天津',
          '上海',
          '重庆',
          '石家庄',
          '太原',
          '呼和浩特',
          '哈尔滨',
          '长春',
          '沈阳',
          '济南',
          '南京',
          '合肥',
          '杭州',
          '南昌',
          '福州',
          '郑州',
          '武汉',
          '长沙',
          '广州',
          '南宁',
          '西安',
          '银川',
          '兰州',
          '西宁',
          '乌鲁木齐',
          '成都',
          '贵阳',
          '昆明',
          '拉萨',
          '海口'
        ]

        // 构造数据
        for (let i = 1; i < randomCount; i++) {
          let cityCenter = mapv.utilCityCenter.getCenterByCityName(
            citys[parseInt(Math.random() * citys.length)]
          )
          node_data[i] = {
            x: cityCenter.lng - 5 + Math.random() * 10,
            y: cityCenter.lat - 5 + Math.random() * 10
          }
          edge_data.push({
            source: ~~(i * Math.random()),
            target: '0'
          })
        }

        let fbundling = mapv
          .utilForceEdgeBundling()
          .nodes(node_data)
          .edges(edge_data)

        let results = fbundling()

        let data = []
        let timeData = []

        for (let i = 0; i < results.length; i++) {
          let line = results[i]
          let coordinates = []
          for (let j = 0; j < line.length; j++) {
            coordinates.push([line[j].x, line[j].y])
            timeData.push({
              geometry: {
                type: 'Point',
                coordinates: [line[j].x, line[j].y]
              },
              count: 1,
              time: j
            })
          }

          data.push({
            geometry: {
              type: 'LineString',
              coordinates: transformCoords(coordinates)
            }
          })

          function transformCoords(coordinates) {
            let coords = []
            coordinates.map(function (coordinate) {
              coords.push(coordinate)
            })
            return coords
          }
        }

        // 构建对应的dataset
        let dataSet1 = new mapv.DataSet(data)

        // 设置对应的参数
        // https://github.com/huiyan-fe/mapv/blob/master/API.md
        let options1 = {
          context: '2d', //cesium必须设置画布为2d
          cesium: {
            postRender: true,
            postRenderFrame: 0
          },
          strokeStyle: 'rgba(55, 50, 250, 0.3)',
          globalCompositeOperation: 'lighter',
          shadowColor: 'rgba(55, 50, 250, 0.5)',
          shadowBlur: 10,
          lineWidth: 1.0,
          draw: 'simple' // 基础绘制
        }

        // 声明cesium的mapv图层并将其显示到三维球上
        let layer = new zondy.layer.MapVLayer({
          data: dataSet1,
          mapVOptions: options1
        })

        map.add(layer)
        // 构建对应的dataset
        let dataSet2 = new mapv.DataSet(timeData)

        let options2 = {
          context: '2d', //cesium必须设置画布为2d
          fillStyle: 'rgba(255, 250, 250, 0.9)',
          globalCompositeOperation: 'lighter',
          size: 1.5,
          animation: {
            type: 'time',
            stepsRange: {
              start: 0,
              end: 100
            },
            trails: 1,
            duration: 5
          },
          draw: 'simple' // 基础绘制
        }
        // 声明cesium的mapv图层并将其显示到三维球上
        let layer2 = new zondy.layer.MapVLayer({
          data: dataSet2,
          mapVOptions: options2
        })

        map.add(layer2)
      }

      function init() {
        //初始化图层管理容器
        map = new zondy.Map()
        //初始化地图视图对象
        sceneViewer = new zondy.cesium.SceneView({
          //视图id
          viewId: 'mapgis-3d-viewer',
          //图层管理容器
          map: map
        })
        //创建切换Cesium版本的按钮
        createChangeTab()
        viewer = sceneViewer.getInnerView()
        // 添加天地图
        const tdtUrl = 'https://t{s}.tianditu.gov.cn/';
        // 服务负载子域
        const subdomains=['0','1','2','3','4','5','6','7'];
        // 叠加影像服务
        const tdtProvider = new zondy.cesium.UrlTemplateImageryProvider({
            url: tdtUrl + 'DataServer?T=img_w&x={x}&y={y}&l={z}&tk=' + getTDTToken(),
            subdomains: subdomains,
            tilingScheme : new Cesium.WebMercatorTilingScheme(),
            maximumLevel : 18
        });
        viewer.imageryLayers.addImageryProvider(tdtProvider)
        initMapVData()
      }
    </script>
  </head>

  <body onload="init()">
    <div id="mapgis-3d-viewer"></div>
  </body>
</html>
```
