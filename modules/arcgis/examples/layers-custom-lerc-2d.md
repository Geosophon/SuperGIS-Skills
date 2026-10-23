# Custom LERC Layer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-custom-lerc-2d/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Custom LERC Layer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
    </style>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>
  </head>


  <body>
    <arcgis-map center="74.5535, 36.50879" zoom="7">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
    </arcgis-map>


    <script type="module">
      // see https://github.com/Esri/lerc
      import { decode as LercDecode, load as LercLoad } from "https://cdn.jsdelivr.net/npm/lerc@4.0.4/+esm";


      const [Map, BaseTileLayer, esriRequest] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/BaseTileLayer.js",
        "@arcgis/core/request.js",
      ]);
      await LercLoad();


      const viewElement = document.querySelector("arcgis-map");


      // Create a subclass of BaseTileLayer
      const LercLayer = BaseTileLayer.createSubclass({
        // lerc layer properties
        properties: {
          urlTemplate: null,
          minElevation: 0,
          maxElevation: 4000,
        },


        // Generates the URL to an image to be requested from the server
        getTileUrl(level, row, col) {
          return this.urlTemplate.replace("{z}", level).replace("{x}", col).replace("{y}", row);
        },


        // fetch tiles visible in the view
        async fetchTile(level, row, col, options) {
          const url = this.getTileUrl(level, row, col);
          // requested encoded elevation information
          // the signal option ensures that obsolete requests are aborted
          const response = await esriRequest(url, {
            responseType: "array-buffer",
            signal: options?.signal,
          });


          // create a canvas to draw the processed image
          const canvas = document.createElement("canvas");
          const context = canvas.getContext("2d");
          const width = this.tileInfo.size[0];
          const height = this.tileInfo.size[1];


          canvas.width = width;
          canvas.height = height;


          // uncompress raw elevation values in lerc format into a pre-allocated array of elevation values.
          const lerc = LercDecode(response.data, { noDataValue: 0 });
          // Array of elevation values
          const pixels = lerc.pixels[0];


          // stats for min, max and no data values for uncompressed elevation
          const stats = lerc.statistics[0];


          // set the min and max elevation values set by the layer
          const min = this.minElevation;
          const max = this.maxElevation;
          const noDataValue = stats.noDataValue;


          // Create a new blank image data object with the specified dimensions.
          // The imageData represents the underlying pixel data of the canvas.
          const imageData = context.createImageData(width, height);


          // get one-dimensional array containing the data in the RGBA order,
          // with integer values between 0 and 255 (included).
          const data = imageData.data;


          const factor = 256 / (max - min);
          let value = 0;
          let j;


          // Loop through the elevation values and assign RGBA values.
          for (let i = 0; i < width * height; i++) {
            // map tile size is 256x256. Elevation values have a
            // tile size of 257 so we skip the last elevation
            // whenever "i" is incremented by 256 to jump to the next row.
            j = i + Math.floor(i / width);
            // Scale the elevation value to determine the yellow shade.
            value = (pixels[j] - min) * factor;


            // create RGBA value for the pixels
            data[i * 4] = value; // r
            data[i * 4 + 1] = value; // g
            data[i * 4 + 2] = 0; // b
            data[i * 4 + 3] = pixels[i] === noDataValue ? 0 : value; // a
          }


          // The elevation change image and ready for display
          context.putImageData(imageData, 0, 0);


          return canvas;
        },
      });


      // create a new instance of the LercLayer
      // assign values for urlTemplate and maxElevation
      const lercLayer = new LercLayer({
        urlTemplate:
          "https://elevation3d.arcgis.com/arcgis/rest/services/WorldElevation3D/Terrain3D/ImageServer/tile/{z}/{y}/{x}",
        maxElevation: 6000,
      });


      // create a new instance of Map and add LercLayer
      viewElement.map = new Map({
        basemap: "dark-gray-vector",
        layers: [lercLayer],
      });
    </script>
  </body>
</html>
```

