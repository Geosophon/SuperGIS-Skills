# Scale feature sizes based on real world sizes (2D)

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/visualization-trees-2d/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Scale feature sizes based on real world sizes (2D) | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <arcgis-map center="-82.441933, 35.611474" zoom="18">
      <arcgis-legend slot="top-right"></arcgis-legend>
    </arcgis-map>
    <script type="module">
      const [Map, FeatureLayer] = await $arcgis.import(["@arcgis/core/Map.js", "@arcgis/core/layers/FeatureLayer.js"]);


      /******************************************************************
       *
       * Create a simple renderer, assign a default symbol. The visual
       * variables will take over and generate a color for each tree based
       * on the amount of carbon storage and it will size each point based
       * on the actual canopy size of the tree.
       *
       * In this case the data has a "Width_EW" field that contains the diameter
       * of the canopy from EW. The diameter there will be used to scale
       * each symbol size as it exists in the real world.
       *
       ******************************************************************/


      const renderer = {
        type: "simple", // autocasts as new SimpleRenderer()
        symbol: {
          type: "simple-marker", // autocasts as new SimpleMarkerSymbol()
          outline: {
            // autocasts as new SimpleLineSymbol()
            color: "lightgray",
            width: 0.5,
          },
        },
        label: "tree",
        visualVariables: [
          {
            type: "size",
            field: "Width_EW",
            valueUnit: "feet", // values of Width_EW are expressed in feet
            valueRepresentation: "diameter",
          },
          {
            type: "color",
            field: "C_Storage", // Carbon storage
            legendOptions: {
              title: "Carbon Storage",
            },
            stops: [
              {
                value: 0,
                color: "#f7fcb9",
              }, // features with zero carbon
              {
                value: 8000,
                color: "#31a354",
              }, // features with 8000 carbon
            ],
            // Values between 0-8000 will be assigned a color proportionally along the ramp
          },
        ],
      };


      // Assign the renderer to the layer
      const layer = new FeatureLayer({
        title: "Carbon storage of trees",
        url: "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/Landscape_Trees/FeatureServer/0",
        renderer: renderer,
      });


      document.querySelector("arcgis-map").map = new Map({
        basemap: "topo-vector",
        layers: [layer],
      });
    </script>
  </body>
</html>
```

