# mapboxgl/example/visualization/mapv/mapvmigrate.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/mapv/mapvmigrate.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <title>迁移图</title>
    <!--引入Echarts-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapv/mapv.js"></script>
    <!--引入Mapboxgl库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.js"></script>
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.css"/>
    <!--plugin脚本库-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-common.min.js"></script>
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/zondyclient/webclient-mapboxgl-plugin.min.js"></script>
    <!--引入jquery-->
    <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/jquery/jquery-3.7.1.min.js"></script>
    <!--示例公共样式-->
    <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
    <script>
      const { SpatialReference } = zondy
      const { WebTileLayer, MapVLayer } = zondy.layer
      const { initializeOptions } = zondy.mapboxgl.util

      // 初始地图视图
      function initViewer() {
        view = new mapboxgl.Map({
          // 容器ID
          container: 'mapgis-viewer',
          // 地图视图坐标系ID
          crs: 'EPSG:3857',
          // 初始化中心点
          center: [112.45, 31.09],
          // 初始化级数
          zoom: 3
        })
      }

      // 添加MapV图层
      function addMapV() {
        var randomCount = 500;

        var node_data = {
          "0": { "x": 108.154518, "y": 36.643346 },
          "1": { "x": 121.485124, "y": 31.235317 },
        };

        var edge_data = [
          { "source": "1", "target": "0" }
        ];

        var citys = ["北京", "天津", "上海", "重庆", "石家庄", "太原", "呼和浩特", "哈尔滨", "长春", "沈阳", "济南", "南京", "合肥", "杭州", "南昌", "福州", "郑州", "武汉", "长沙", "广州", "南宁", "西安", "银川", "兰州", "西宁", "乌鲁木齐", "成都", "贵阳", "昆明", "拉萨", "海口"];

        // 构造数据
        for (var i = 1; i < randomCount; i++) {
          var cityCenter = mapv.utilCityCenter.getCenterByCityName(citys[parseInt(Math.random() * citys.length)]);
          node_data[i] = {
            x: cityCenter.lng - 5 + Math.random() * 10,
            y: cityCenter.lat - 5 + Math.random() * 10,
          };
          edge_data.push(
            { "source": ~~(i * Math.random()), "target": '0' }
          );
        }

        var fbundling = mapv.utilForceEdgeBundling()
          .nodes(node_data)
          .edges(edge_data);

        var results = fbundling();

        var data = [];
        var timeData = [];

        for (var i = 0; i < results.length; i++) {
          var line = results[i];
          var coordinates = [];
          for (var j = 0; j < line.length; j++) {
            coordinates.push([line[j].x, line[j].y]);
            timeData.push({
              geometry: {
                type: 'Point',
                coordinates: [line[j].x, line[j].y]
              },
              count: 1,
              time: j
            });
          }

          data.push({
            geometry: {
              type: 'LineString',
              coordinates: transformCoords(coordinates)
            }
          });

          function transformCoords(coordinates) {
            var coords = [];
            coordinates.map(function (coordinate) {
              coords.push(coordinate);
            });
            return coords;
          }
        }

        var dataSet1 = new mapv.DataSet(data);

        var options1 = {
          context: '2d',
          strokeStyle: 'rgba(55, 50, 250, 0.3)',
          globalCompositeOperation: 'lighter',
          shadowColor: 'rgba(55, 50, 250, 0.5)',
          shadowBlur: 10,
          lineWidth: 1.0,
          draw: 'simple'
        };

        // 构造MapV图层
        const mapVLayer = new zondy.layer.MapVLayer({
          data: dataSet1,
          mapVOptions: options1
        });
        // 添加mapV图层
        new zondy.mapboxgl.layer.MapVLayer(view, mapVLayer.data, mapVLayer.mapVOptions)

        var dataSet2 = new mapv.DataSet(timeData);

        var options2 = {
          context: '2d',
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
          draw: 'simple'
        };

        // 构造MapV图层
        const mapVLayer2 = new zondy.layer.MapVLayer({
          data: dataSet2,
          mapVOptions: options2
        });
        // 添加mapV图层
        new zondy.mapboxgl.layer.MapVLayer(view, mapVLayer2.data, mapVLayer2.mapVOptions)
      }

      // 添加瓦片图层
      function addLayer() {
        const layer = new WebTileLayer({
          // 加载经纬度的影像地图
          url: "http://t1.tianditu.com/DataServer?T=img_w&x={col}&y={row}&l={level}",
          // 天地图必须加token，且token名为tk
          tokenKey: "tk",
          // token请在天地图官网申请
          tokenValue: "63c5c4f101d68229494bb45d3bf60277",
          // 指定坐标系
          spatialReference: new SpatialReference({ wkid: 3857 })
        })
        // 加载图层元数据
        layer.load().then(() => {
          // 构建mapboxgl引擎需要的样式
          const style = initializeOptions(layer)
          // 添加到mapboxgl地图对象中
          addStyleToMapboxglMap(style)
        })
      }

      // 添加到mapboxgl地图对象中
      function addStyleToMapboxglMap(style) {
        const { sources, layers } = style
        const sourcesArr = Object.entries(sources)
        for (let i = 0; i < sourcesArr.length; i++) {
          const sourceArr = sourcesArr[i]
          view.addSource(sourceArr[0], sourceArr[1])
        }
        for (let j = 0; j < layers.length; j++) {
          view.addLayer(layers[j])
        }
        return true
      }

      // 地图初始化函数
      function init() {
        // 初始地图视图
        initViewer()
        // 添加地图图片图层
        addLayer()
        // 添加MapV图层
        addMapV()
      }
    </script>
</head>
<body onload="init()">
<div id="mapgis-viewer">
    <div id="mouse-position">
    </div>
</div>
</body>
</html>
```
