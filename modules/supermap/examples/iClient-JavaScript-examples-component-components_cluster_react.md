# iClient-JavaScript/examples/component/components_cluster_react.html

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`refs/iClient-JavaScript/examples/component/components_cluster_react.html`

## 页面

```html
<!--********************************************************************
* Copyright© 2000 - 2026 SuperMap Software Co.Ltd. All rights reserved.
*********************************************************************-->
<!--********************************************************************
* 该示例需要引入 
* PapaParse (https://github.com/mholt/PapaParse)
* mapbox-gl-enhance (https://iclient.supermap.io/web/libs/mapbox-gl-js-enhance/1.12.1-13/mapbox-gl-enhance.js)
*********************************************************************-->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title data-i18n="resources.title_componentsCluster_React"></title>
    <script type="text/javascript" include="react,jquery,papaparse" src="../js/include-web.js"></script>
    <script include="antd,iclient-mapboxgl-react,mapbox-gl-enhance" src="../../dist/mapboxgl/include-mapboxgl.js"></script>
    <style>
      html,
      body {
        height: 100%;
        margin: 0;
        padding: 0;
      }
      #main {
        height: 100%;
      }
    </style>
  </head>
  <body>
    <div id="main"></div>
    <script type="text/babel">
      // import {SmClusterLayer} from '@supermapgis/react-iclient'
      var SmWebMap = SuperMap.Components.SmWebMap;
      var SmClusterLayer = SuperMap.Components.SmClusterLayer;

      $.get('../data/chinaEarthquake.csv', function(response) {
        var dataObj = Papa.parse(response, {
          skipEmptyLines: true,
          header: true
        });

        var data = dataObj.data;
        var geojson = {
          type: 'FeatureCollection',
          features: []
        };

        for (var i = 0; i < data.length; i++) {
          var item = data[i];
          var date = new Date(item.date);
          var year = date.getFullYear();

          //2w+地震数据
          if (year > 2000 && year < 2015) {
            var feature = {
              type: 'feature',
              geometry: {
                type: 'Point',
                coordinates: []
              },
              properties: {
                value: parseFloat(item.level)
              }
            };
            feature.geometry.coordinates = [parseFloat(item.X), parseFloat(item.Y)];
            geojson.features.push(feature);
          }
        }

        ReactDOM.render(
          <SmWebMap mapId='1329428269' serverUrl='https://iportal.supermap.io/iportal'>
            <SmClusterLayer data={geojson} radius={100} />
          </SmWebMap>,
          document.getElementById('main')
        );
      });
    </script>
  </body>
</html>
```
