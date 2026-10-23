# common/example/visualization/mapv/mapv-path-converge.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/common/example/visualization/mapv/mapv-path-converge.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>轨迹汇聚</title>
    <!--引入mapv-->
    <script type="text/javascript" src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapv/mapv.min.js"></script>
    <!-- 引入地图引擎库 -->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/include-lib-local-upgrade.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/assets/js/TDT-token.js"></script>
    <!--示例中面板、按钮等，第三方layui的js库与css样式-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/layui.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/layui/css/layui.css" />
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script type="text/javascript">
      //使用严格模式
      'use strict'
      // 定义二维视图的主要类

      let map, view, geometryServer, featureServer, graphicsLayer
      const {
        WMTSLayer
      } = zondy.layer
      const { Map, SpatialReference } = zondy
      const { Projection, Point } = zondy.geometry

      // 初始化地图
      function init() {
        // 初始化地图视图
        initView()
        // 添加WMTS图层
        addWMTSLayer()
        // 初始化MapV数据
        initMapVData()
      }

      // 初始二维地图
      function initView() {
        // 初始化图层管理容器
        map = new Map()
        // 初始化地图视图对象
        view = createView('mapgis-viewer', map)
      }

      function initMapVData() {
        let randomCount = 500;

        let node_data = {
          "0": {
            x: 108.154518,
            y: 36.643346,
          },
          "1": {
            x: 121.485124,
            y: 31.235317,
          },
        };

        let edge_data = [
          {
            source: "1",
            target: "0",
          },
        ];

        let citys = ["北京", "天津", "上海", "重庆", "石家庄", "太原", "呼和浩特", "哈尔滨", "长春", "沈阳", "济南",
          "南京", "合肥", "杭州", "南昌", "福州", "郑州", "武汉", "长沙", "广州", "南宁", "西安", "银川", "兰州", "西宁",
          "乌鲁木齐", "成都", "贵阳", "昆明", "拉萨", "海口"];

        // 构造数据
        for (let i = 1; i < randomCount; i++) {
          let cityCenter = mapv.utilCityCenter.getCenterByCityName(
            citys[parseInt(Math.random() * citys.length)]
          );
          node_data[i] = {
            x: cityCenter.lng - 5 + Math.random() * 10,
            y: cityCenter.lat - 5 + Math.random() * 10,
          };
          edge_data.push({
            source: ~~(i * Math.random()),
            target: "0",
          });
        }

        let fbundling = mapv.utilForceEdgeBundling().nodes(node_data).edges(edge_data);

        let results = fbundling();

        let data = [];
        let timeData = [];

        for (let i = 0; i < results.length; i++) {
          let line = results[i];
          let coordinates = [];
          for (let j = 0; j < line.length; j++) {
            coordinates.push([line[j].x, line[j].y]);
            timeData.push({
              geometry: {
                type: "Point",
                coordinates: [line[j].x, line[j].y],
              },
              count: 1,
              time: j,
            });
          }

          data.push({
            geometry: {
              type: "LineString",
              coordinates: transformCoords(coordinates),
            },
          });

          function transformCoords(coordinates) {
            let coords = [];
            coordinates.map(function (coordinate) {
              coords.push(coordinate);
            });
            return coords;
          }
        }

        // 构建对应的dataset
        let dataSet1 = new mapv.DataSet(data);

        // 设置对应的参数
        // https://github.com/huiyan-fe/mapv/blob/master/API.md
        let options1 = {
          context: "2d", //cesium必须设置画布为2d
          cesium: {
            postRender: true,
            postRenderFrame: 0,
          },
          strokeStyle: "rgba(55, 50, 250, 0.3)",
          globalCompositeOperation: "lighter",
          shadowColor: "rgba(55, 50, 250, 0.5)",
          shadowBlur: 10,
          lineWidth: 1.0,
          draw: "simple", // 基础绘制
        };

        // 声明cesium的mapv图层并将其显示到三维球上
        let layer = new zondy.layer.MapVLayer({
          data: dataSet1,
          mapVOptions: options1
        });

        map.add(layer);
        // 构建对应的dataset
        let dataSet2 = new mapv.DataSet(timeData);

        let options2 = {
          context: "2d", //cesium必须设置画布为2d
          fillStyle: "rgba(255, 250, 250, 0.9)",
          globalCompositeOperation: "lighter",
          size: 1.5,
          animation: {
            type: "time",
            stepsRange: {
              start: 0,
              end: 100,
            },
            trails: 1,
            duration: 5,
          },
          draw: "simple", // 基础绘制
        };
        // 声明cesium的mapv图层并将其显示到三维球上
        let layer2 = new zondy.layer.MapVLayer({
          data: dataSet2,
          mapVOptions: options2
        });

        map.add(layer2);
      }

      // 添加WMTS图层
      function addWMTSLayer() {
        const wmtsLayer = new WMTSLayer({
          // 加载经纬度的影像地图
          url: 'http://t6.tianditu.gov.cn/img_c/wmts',
          // 天地图必须加token，且token名为tk
          tokenKey: 'tk',
          // token请在天地图官网申请
          tokenValue: getTDTToken()
        })
        map.add(wmtsLayer)
        // 图层加载完毕
        wmtsLayer.on('layerview-created', function (result) {
          console.log('加载完毕:', result.layer)
          view.goTo({
            center: new Point({
              coordinates: [12520996.73, 3637179.55, 4000000],
              spatialReference: new SpatialReference({
                wkid: 3857
              })
            }),
            zoom: 5
          })
        })
      }
    </script>
</head>

<body onload="init();">
<!--  视图容器div  -->
<div id="mapgis-viewer" style="position: absolute; width: 100%; height: 100%"></div>
</body>
</html>
```
