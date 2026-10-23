# mapboxgl/example/visualization/mapv/mapvpath_converge.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/mapv/mapvpath_converge.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <title>轨迹汇聚</title>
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
      var data = [];
      var timeData = [];

      function curive(fromPoint, endPoint, n) {
        var delLng = (endPoint.lng - fromPoint.lng) / n;
        var delLat = (endPoint.lat - fromPoint.lat) / n;

        for (var i = 0; i < n; i++) {
          var pointNLng = fromPoint.lng + delLng * i;
          var pointNLat = fromPoint.lat + delLat * i;
          timeData.push({
            geometry: {
              type: 'Point',
              coordinates: [pointNLng, pointNLat]
            },
            count: 1,
            time: i
          });
        }
      }


      // 构造数据
      $.ajax({
        url: 'http://YOUR_MAPGIS_HOST:8200/Vector/csv/migrate/qianxi-time.csv',
        success: function (rs) {
          var items = rs.split('|');
          for (var i = 0; i < items.length; i++) {
            var itemArr = items[i].split(/\n/);
            for (var k = 0; k < itemArr.length; k++) {
              if (!!itemArr[k]) {
                var item = itemArr[k].split(/\t/);
                if (item[0] === '起点城市' || item[0] === '迁出城市') {
                  var cityBegin = item[1];
                }
                if (item[0] !== '起点城市' || item[0] !== '迁出城市' && item.length > 1) {
                  var cityCenter1 = mapv.utilCityCenter.getCenterByCityName(item[0].replace(/市|省/, ""));
                  var cityCenter2 = mapv.utilCityCenter.getCenterByCityName(cityBegin.replace(/市|省/, "").trim());
                  if (cityCenter1) {
                    if (Math.random() > 0.7) {
                      curive(cityCenter2, cityCenter1, 50);
                    }
                    data.push({
                      geometry: {
                        type: 'LineString',
                        coordinates: [
                          [cityCenter1.lng, cityCenter1.lat],
                          [cityCenter2.lng, cityCenter2.lat]
                        ]
                      },
                      count: 100 * Math.random()
                    });
                  }
                }
              }
            }
          }

          var dataSet = new mapv.DataSet(data);
          var options = {
            strokeStyle: 'rgba(55, 50, 250, 0.3)',
            globalCompositeOperation: 'lighter',
            shadowColor: 'rgba(55, 50, 250, 0.5)',
            methods: {
              click: function (item) { }
            },
            gradient: {
              0: 'rgba(55, 50, 250, 0)',
              1: 'rgba(55, 50, 250, 1)'
            },
            lineWidth: .2,
            draw: 'intensity'
          };

          const mapVLayer = new zondy.layer.MapVLayer({
            data: dataSet,
            mapVOptions: options,
          });
          // 添加mapV图层
          new zondy.mapboxgl.layer.MapVLayer(view, mapVLayer.data, mapVLayer.mapVOptions)

          var dataSet2 = new mapv.DataSet(timeData);
          var options2 = {
            fillStyle: 'rgba(255, 250, 250, 0.9)',
            size: .5,
            animation: {
              type: 'time',
              stepsRange: {
                start: 0,
                end: 50
              },
              trails: 1,
              duration: 5,
            },
            draw: 'simple'
          };
          const mapVLayer2 = new zondy.layer.MapVLayer({
            data: dataSet2,
            mapVOptions: options2
          });
          // 添加mapV图层
          new zondy.mapboxgl.layer.MapVLayer(view, mapVLayer2.data, mapVLayer2.mapVOptions)
        }
      });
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
