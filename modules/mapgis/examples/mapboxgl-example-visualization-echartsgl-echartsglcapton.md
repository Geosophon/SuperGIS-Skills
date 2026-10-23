# mapboxgl/example/visualization/echartsgl/echartsglcapton.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/echartsgl/echartsglcapton.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <title>开普敦出租车</title>
  <!--引入Echarts-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echarts.min-4.0.js"></script>
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/echarts/echartsgl.min.js"></script>
  <!--引入Mapboxgl库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.js"></script>
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/mapboxgl/mapbox-gl.css"/>
  <!--引入shapefile库-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/shapefile/shapefile.js"></script>
  <!--示例公共样式-->
  <link rel="stylesheet" href="http://YOUR_MAPGIS_HOST:8086/static/libs/css/style.css"/>
  <!--引入jquery-->
  <script src="http://YOUR_MAPGIS_HOST:8086/static/libs/cdn/jquery/jquery-3.7.1.min.js"></script>
  <style>
    #mapid {
      position: absolute;
      top: 0;
      bottom: 0;
      height: 100%;
      width: 100%;
    }
  </style>
</head>

<body>
  <div id="mapid">
  </div>
  <div id="mouse-position">
  </div>
  <script>
    var mousePosition = document.getElementById('mouse-position')
    //一定要去mapbox注册一个key,这个key会失效的
    mapboxgl.accessToken =
      'YOUR_TOKEN';
    var myChart = echarts.init(document.getElementById('mapid'), null, {
      devicePixelRatio: 1
    });
    var ENCODE_SCALE = 1e6;
    var geoJSON = {
      features: []
    };

    refreshHistory();

    function decodeLine(line) {
      var result = [];
      var prevX = line[0];
      var prevY = line[1];

      for (var i = 0; i < line[2].length; i += 2) {
        var x = line[2].charCodeAt(i) - 64;
        var y = line[2].charCodeAt(i + 1) - 64;
        // ZigZag decoding
        x = (x >> 1) ^ (-(x & 1));
        y = (y >> 1) ^ (-(y & 1));
        // Delta deocding
        x += prevX;
        y += prevY;

        prevX = x;
        prevY = y;
        // Dequantize
        result.push([x / ENCODE_SCALE, y / ENCODE_SCALE, 10]);
      }
      return result;
    }

    function refreshHistory() {
      var regions = [];
      var readShp = new Promise(function (resolve, reject) {
        shapefile.open('http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/capeton/buildings.shp', 'http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/capeton/buildings.dbf')
          .then(source => source.read()
            .then(function append(result) {
              if (result.done) {
                resolve();
                return;
              }
              var feature = result.value;
              feature.properties.name = geoJSON.features.length + '';
              regions.push({
                name: geoJSON.features.length + '',
                value: 1,
                height: feature.properties.SHAPE_leng * 10000
              })
              geoJSON.features.push(feature);
              return source.read().then(append);
            })
          );
      });

      myChart.showLoading();

      Promise.all([$.getJSON('http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/capeton/taxi.json'), readShp])
        .then(function ([data, lastFeature]) {

          var lines = data.map(function (track) {
            return {
              coords: decodeLine(track)
            };
          });

          myChart.hideLoading();

          echarts.registerMap('buildings', geoJSON);

          myChart.setOption({
            mapbox: {
              center: [18.424552361777955, -33.92188144682616],
              zoom: 14,
              pitch: 50,
              bearing: -10,
              altitudeScale: 2,
              style: 'mapbox://styles/mapbox/dark-v9',
              postEffect: {
                enable: true,
                screenSpaceAmbientOcclusion: {
                  enable: true,
                  intensity: 1.2,
                  radius: 6,
                  quality: 'high'
                },
                screenSpaceReflection: {
                  enable: true
                }
              },
              light: {
                main: {
                  intensity: 1,
                  shadow: true,
                  shadowQuality: 'high'
                },
                ambient: {
                  intensity: 0.
                },
                ambientCubemap: {
                  texture: 'http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/capeton/data.hdr',
                  exposure: 1,
                  diffuseIntensity: 0.5,
                  specularIntensity: 2
                }
              }
            },
            series: [{
              type: 'lines3D',
              coordinateSystem: 'mapbox',
              effect: {
                show: true,
                constantSpeed: 5,
                trailWidth: 2,
                trailLength: 0.8,
                trailOpacity: 1,
                spotIntensity: 10
              },

              blendMode: 'lighter',
              polyline: true,

              lineStyle: {
                width: 0.1,
                color: 'rgb(200, 40, 0)',
                opacity: 0.
              },

              data: lines
            }, {
              type: 'map3D',
              map: 'buildings',

              coordinateSystem: 'mapbox',
              shading: 'realistic',
              silent: true,

              instancing: true,
              data: regions,

              realisticMaterial: {
                metalness: 1,
                roughness: 0.2,
              }
            }]
          });
          var mapbox = myChart.getModel().getComponent('mapbox3D').getMapbox();
          mapbox.addControl(new MapboxLanguage(), 'top-right'); //中文支持
          //注册鼠标移动事件
          mapbox.on('mousemove', function (e) {
            //经纬度坐标转web墨卡托
            const earthRad = 6378137.0;
            const x = e.lngLat.lng * Math.PI / 180 * earthRad;
            const a = e.lngLat.lat * Math.PI / 180;
            const y = earthRad / 2 * Math.log((1.0 + Math.sin(a)) / (1.0 - Math.sin(a)));
            mousePosition.innerHTML = "X轴：" + x.toFixed(2) + "，Y轴：" + y.toFixed(2);
          });
        });
    }
    window.addEventListener('keydown', function () {
      myChart.dispatchAction({
        type: 'lines3DToggleEffect',
        seriesIndex: 0
      });
    });
  </script>
</body>

</html>
```
