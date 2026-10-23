# mapboxgl/example/visualization/echartsgl/echartsglnewyork.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/echartsgl/echartsglnewyork.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <title>纽约公交夜景</title>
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
      width: 100%;
    }
  </style>
</head>

<body>
  <div id="mapid"></div>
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
    myChart.showLoading();

    $.getJSON('http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/newyork/buildings.json', function (buildingsGeoJSON) {

      var builds = buildingsGeoJSON.map(function (feature) {
        return {
          "type": "Feature",
          "properties": {
            "name": Math.random().toString(),
            "height": feature.height || 100
          },
          "geometry": {
            "type": "Polygon",
            "coordinates": [feature.polygon]
          }

        }

      })

      echarts.registerMap('buildings', {
        "features": builds
      });

      var regionsData = builds.map(function (feature) {
        return {
          name: feature.properties.name,
          value: Math.random() * 1,
          height: feature.properties.height,
          itemStyle: {
            color: 'white',
            borderColor: 'white'
          }
        };
      });


      $.getJSON('http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/newyork/lines.json', function (linesData) {
        myChart.hideLoading();
        var data = linesData.features;

        var hStep = 300 / (data.length - 1);
        var taxiRoutes = [];
        var i = 0;
        for (var x in data) {
          var lnglats = data[x].geometry.coordinates
          taxiRoutes.push({
            coords: lnglats,
            lineStyle: {
              color: echarts.color.modifyHSL('#5A94DF', Math.round(hStep * x))

            },
            value: Math.random() * 200
          })
        }

        myChart.setOption({
          mapbox: {
            center: [-74.01164278497646, 40.70769573605318],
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
          series: [
            /* {
                          type: 'map3D',
                          map: 'buildings',
                          coordinateSystem: 'mapbox',

                          itemStyle: {
                            color: '#444'
                          },

                          shading: 'realistic',
                          silent: true,
                          instancing: true,

                          data: regionsData,
                          realisticMaterial: {
                            metalness: 1,
                            roughness: 0.2,
                          }
                        }, */
            {
              type: 'map3D',
              map: 'buildings',

              coordinateSystem: 'mapbox',
              shading: 'realistic',
              silent: true,

              instancing: true,
              data: regionsData,

              realisticMaterial: {
                metalness: 1,
                roughness: 0.2,
              }
            },
            {
              type: 'lines3D',
              coordinateSystem: 'mapbox',
              effect: {
                show: true,
                constantSpeed: 1,
                trailWidth: 3,
                trailLength: 1,
                trailOpacity: 1,
                spotIntensity: 10
              },

              blendMode: 'lighter',

              polyline: true,

              data: taxiRoutes
            }
          ]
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



    });

    window.addEventListener('resize', function () {
      myChart.resize();
    });
  </script>
</body>

</html>
```
