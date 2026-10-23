# Intro to WCSLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-wcslayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Intro to WCSLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <arcgis-map center="-120, 35">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand expand-tooltip="Legend" slot="bottom-left">
        <arcgis-legend></arcgis-legend>
      </arcgis-expand>
    </arcgis-map>


    <script type="module">
      const [Extent, Map, WCSLayer] = await $arcgis.import([
        "@arcgis/core/geometry/Extent.js",
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/WCSLayer.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");




      // Create raster-stretch renderer using three standard deviations and multipart color ramps.
      const renderer = {
        type: "raster-stretch",
        stretchType: "min-max",
        customStatistics: [{ min: 0.236999, max: 29.722, avg: 1, stddev: 1 }],
        numberOfStandardDeviations: 3,
        colorRamp: {
          type: "multipart",
          colorRamps: [
            { fromColor: [0, 0, 255], toColor: [0, 255, 255] },
            { fromColor: [0, 255, 255], toColor: [255, 255, 0] },
            { fromColor: [255, 255, 0], toColor: [255, 0, 0] },
          ],
        },
      };






      // Create the WCS layer with a renderer and custom parameters.
      const layer = new WCSLayer({
        url: "https://sampleserver6dev.arcgisonline.com/arcgis/services/Multidimensional_Transposed_CRF/ImageServer/WCSServer",
        title: "Sea temperature",
        opacity: 0.5,
        renderer: renderer,
        multidimensionalDefinition: [
          // Display slices for 2013 March 17 at 18:00 GMT.
          { variableName: "water_temp", dimensionName: "StdTime", values: [1363543200000], isSlice: true },
          // Display slices with a depth of 0 meters — the surface.
          { variableName: "water_temp", dimensionName: "StdZ", values: [0], isSlice: true },
        ],
      });


      // Load the layer before the map so that its fullExtent property is already available.
      await layer.load();


      // Apply extent and scale constraints to the map.
      viewElement.constraints = { geometry: layer.fullExtent, minScale: 40000000 };




      // Create the map and add the WCS layer to it.
      const map = new Map({ basemap: "gray-vector", layers: [layer] });
      viewElement.map = map;
    </script>
  </body>
</html>
```

