# Custom BlendLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-custom-blendlayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Custom BlendLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <arcgis-map center="-112.656079, 36.301955" zoom="11">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-layer-list slot="top-right"></arcgis-layer-list>
    </arcgis-map>


    <script type="module">
      const [Map, TileLayer, BaseTileLayer, promiseUtils] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/TileLayer.js",
        "@arcgis/core/layers/BaseTileLayer.js",
        "@arcgis/core/core/promiseUtils.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");
      viewElement.constraints = {
        snapToZoom: false,
      };


      const BlendLayer = BaseTileLayer.createSubclass({
        // Add a multiplyLayers property.
        // Stores the tile layers that will be blended with the multiply operation.
        properties: {
          multiplyLayers: null,
        },


        // Loads each tile layer before the BlendLayer is rendered.
        load() {
          // call load method on each tile layer stored in multiplyLayers property
          this.multiplyLayers.forEach((layer) => {
            // The tile layers must load() prior to the BlendLayer
            // resolving and moving to the "loaded" status.
            this.addResolvingPromise(layer.load());
          }, this);
        },


        // Fetches the tile(s) visible in the view
        async fetchTile(level, row, col, options) {
          const tilePromises = this.multiplyLayers.map((layer) => {
            // calls fetchTile() on the tile layers returned in multiplyLayers property
            // for the tiles visible in the view
            return layer.fetchTile(level, row, col, options);
          });


          const results = await promiseUtils.eachAlways(tilePromises);


          // Re-throw abort errors caught by eachAlways.
          if (options?.signal?.aborted) {
            throw promiseUtils.createAbortError();
          }


          // create a canvas
          const width = this.tileInfo.size[0];
          const height = this.tileInfo.size[0];
          const canvas = document.createElement("canvas");
          const context = canvas.getContext("2d");


          canvas.width = width;
          canvas.height = height;


          // multiply - multiplies the numbers for each pixel of the top layer (nat geo)
          // with the corresponding pixel for the bottom layer (hillshade).
          context.globalCompositeOperation = "multiply";
          results.forEach((result) => {
            const image = result.value;
            context.drawImage(image, 0, 0, width, height);
          });


          return canvas;
        },
      });


      // natGeoLayer and hillShadeLayer are added to
      // multiplyLayers property of the BlendLayer
      const natGeoLayer = new TileLayer({
        url: "https://services.arcgisonline.com/arcgis/rest/services/NatGeo_World_Map/MapServer",
      });


      const hillShadeLayer = new TileLayer({
        url: "https://services.arcgisonline.com/arcgis/rest/services/Elevation/World_Hillshade/MapServer",
      });


      // Create a new instance of BlendLayer
      // add natGeoLayer and hillShadeLayer to multiplyLayers property
      const blendLayer = new BlendLayer({
        multiplyLayers: [hillShadeLayer, natGeoLayer],
        title: "Blended NatGeo World Map",
        copyright: "Blended National Geographic Layer",
      });


      // Add natGeoLayer and blendLayer to the map
      viewElement.map = new Map({
        layers: [natGeoLayer, blendLayer],
      });
    </script>
  </body>
</html>
```

