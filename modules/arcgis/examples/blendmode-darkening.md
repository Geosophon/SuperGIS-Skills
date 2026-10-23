# Multiply blendMode

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/blendmode-darkening/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Multiply blendMode | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <arcgis-map center="-98, 38" zoom="4">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
    </arcgis-map>


    <script type="module">
      const [Map, FeatureLayer] = await $arcgis.import(["@arcgis/core/Map.js", "@arcgis/core/layers/FeatureLayer.js"]);


      const viewElement = document.querySelector("arcgis-map");




      // Multiply blend mode emphasizes the darkest parts of overlapping layers
      // by multiplying colors of the top layer and the background layer.
      // apply multiply blend mode to show the dark labels of the basemap
      // to show through the featurelayer.
      const layer = new FeatureLayer({
        url: "https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/ACS_Housing_Tenure_by_Heating_Fuel_Boundaries/FeatureServer/1",
        minScale: 0,
        blendMode: "multiply", // darken, tint also can be applied
      });




      const map = new Map({
        basemap: {
          portalItem: {
            id: "75a3ce8990674a5ebd5b9ab66bdab893", //newspaper vector tiles style
          },
        },
        layers: [layer],
      });


      viewElement.map = map;
    </script>
  </body>
</html>
```

