# Visualize data with rotation

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/visualization-vv-rotation/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Visualize data with rotation | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
    </style>
  </head>


  <body>
    <arcgis-map basemap="satellite" center="14,52" zoom="4">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
    </arcgis-map>
    <script type="module">
      const FeatureLayer = await $arcgis.import("@arcgis/core/layers/FeatureLayer.js");


      // Create an arrow symbol using an SVG path
      // Since the arrow points downward, we set
      // the angle to 180 degrees to point to
      // 0 geographic degrees north


      const symbol = {
        type: "simple-marker", // autocasts as new SimpleMarkerSymbol()
        path: "M14.5,29 23.5,0 14.5,9 5.5,0z",
        color: "#ffff00",
        outline: {
          color: [0, 0, 0, 0.7],
          width: 0.5,
        },
        angle: 180,
        size: 15,
      };


      /******************************************************
       *
       * Create a SimpleRenderer where each feature will be
       * rendered with the same symbol (in this case, an arrow).
       * Set the symbol on the renderer and a "rotation"
       * visual variable that points to a field in the stream service
       * that contains heading information for each feature.
       * The "geographic" rotation type assumes 0 degrees is due north.
       *
       * The size visual variable resizes each symbol
       * based on the feature's wind speed.
       *
       *******************************************************/


      const rotationRenderer = {
        type: "simple", // autocasts as new SimpleRenderer()
        symbol: symbol,
        visualVariables: [
          {
            type: "rotation",
            field: "WIND_DIRECT",
            rotationType: "geographic",
          },
          {
            type: "size",
            field: "WIND_SPEED",
            minDataValue: 0,
            maxDataValue: 60,
            minSize: 8,
            maxSize: 40,
          },
        ],
      };


      // Construct the layer and add it to the map
      const layer = new FeatureLayer({
        url: "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/weather_stations_010417/FeatureServer/0",
        renderer: rotationRenderer,
      });


      // Get a reference to the Map component element.
      const viewElement = document.querySelector("arcgis-map");
      await viewElement.viewOnReady();
      viewElement.map.add(layer);
    </script>
  </body>
</html>
```

