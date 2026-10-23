# mapboxgl/example/visualization/echartsgl/echartsglbuildings.htm

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/MapGIS/WebClient-Samples/public/static/modules/mapboxgl/example/visualization/echartsgl/echartsglbuildings.htm`

## 页面

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">

<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <title>彩色建筑图</title>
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
    myChart.showLoading();
    $.getJSON('http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/buildings/data.json', function (buildingsGeoJSON) {

      echarts.registerMap('buildings', buildingsGeoJSON);

      myChart.hideLoading();

      var regionsData = buildingsGeoJSON.features.map(function (feature) {
        return {
          name: feature.properties.name,
          value: Math.random(),
          height: +feature.properties.height * 10
        };
      });

      myChart.setOption({
        visualMap: {
          show: false,
          min: 0.4,
          max: 1,
          inRange: {
            color: ['#313695', '#4575b4', '#74add1', '#abd9e9', '#e0f3f8', '#ffffbf', '#fee090', '#fdae61',
              '#f46d43', '#d73027', '#a50026'
            ]
          }
        },
        mapbox: {
          center: [13.409779, 52.520645],
          zoom: 13,
          pitch: 50,
          bearing: -10,
          style: 'mapbox://styles/mapbox/dark-v9',
          postEffect: {
            enable: true,
            SSAO: {
              enable: true,
              intensity: 1.3,
              radius: 5
            },
            screenSpaceReflection: {
              enable: false
            },
            depthOfField: {
              enable: true,
              blurRadius: 4,
              focalDistance: 90
            }
          },
          light: {
            main: {
              intensity: 3,
              alpha: -40,
              shadow: true,
              shadowQuality: 'high'
            },
            ambient: {
              intensity: 0.
            },
            ambientCubemap: {
              texture: 'http://YOUR_MAPGIS_HOST:8200/Vector/echartsgl/buildings/data.hdr',
              exposure: 1,
              diffuseIntensity: 0.5,
              specularIntensity: 1
            }
          }
        },
        series: [{
          type: 'map3D',
          coordinateSystem: 'mapbox',
          map: 'buildings',
          data: regionsData,
          shading: 'realistic',
          instancing: true,
          silent: true,
          itemStyle: {
            areaColor: '#fff'
          },
          realisticMaterial: {
            metalness: 0,
            roughness: 0.0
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
