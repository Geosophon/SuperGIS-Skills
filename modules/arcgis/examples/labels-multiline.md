# Multi-line labels

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/labels-multiline/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Multi-line labels | Sample | ArcGIS Maps SDK for JavaScript</title>


    <link rel="stylesheet" href="https://js.arcgis.com/5.1/esri/themes/light/main.css" />
    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body,
      #viewDiv {
        height: 100%;
        margin: 0;
      }
    </style>


    <script type="text/plain" id="label-expression">
      var DEG = $feature.WIND_DIRECT;
      var SPEED = $feature.WIND_SPEED;
      var DIR = When( SPEED == 0, null,
        (DEG < 22.5 &#x26;&#x26; DEG >= 0) || DEG > 337.5, 'N',
        DEG >= 22.5 &#x26;&#x26; DEG < 67.5, 'NE',
        DEG >= 67.5 &#x26;&#x26; DEG < 112.5, 'E',
        DEG >= 112.5 &#x26;&#x26; DEG < 157.5, 'SE',
        DEG >= 157.5 &#x26;&#x26; DEG < 202.5, 'S',
        DEG >= 202.5 &#x26;&#x26; DEG < 247.5, 'SW',
        DEG >= 247.5 &#x26;&#x26; DEG < 292.5, 'W',
        DEG >= 292.5 &#x26;&#x26; DEG < 337.5, 'NW', null );
      var WIND = SPEED + ' mph ' + DIR;
      var TEMP = Round($feature.TEMP) + '° F';
      var RH = $feature.R_HUMIDITY + '% RH';
      var NAME = $feature.STATION_NAME;
      var labels = [ NAME, TEMP, WIND, RH ];
      return Concatenate(labels, TextFormatting.NewLine);
    </script>


    <script type="module">
      const [WebMap, MapView, FeatureLayer] = await $arcgis.import([
        "@arcgis/core/WebMap.js",
        "@arcgis/core/views/MapView.js",
        "@arcgis/core/layers/FeatureLayer.js",
      ]);


      const minScale = 250000000;
      const serviceUrl =
        "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/weather_stations_010417/FeatureServer/0";


      const view = new MapView({
        container: "viewDiv",
        map: new WebMap({
          portalItem: {
            id: "372b7caa8fe340b0a6300df93ef18a7e",
          },
          layers: [
            new FeatureLayer({
              url: serviceUrl,
              renderer: {
                type: "simple",
                symbol: {
                  type: "simple-marker",
                  color: [75, 75, 75, 0.7],
                  size: 4,
                  outline: null,
                },
              },
              labelingInfo: [
                {
                  labelExpressionInfo: {
                    expression: document.getElementById("label-expression").text,
                  },
                  labelPlacement: "center-right",
                  minScale: minScale,
                  symbol: {
                    type: "text", // autocasts as new TextSymbol()
                    font: {
                      size: 9,
                      family: "Noto Sans",
                    },
                    horizontalAlignment: "left",
                    color: "#2b2b2b",
                  },
                },
              ],
            }),
          ],
        }),
        center: [-117.842, 33.799],
        zoom: 9,
      });
    </script>
  </head>


  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```

