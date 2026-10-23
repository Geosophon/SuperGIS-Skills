# Custom DynamicLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-custom-dynamiclayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Custom DynamicLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <arcgis-map center="-4.487534, 48.388673" zoom="16">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-layer-list slot="top-right"></arcgis-layer-list>
    </arcgis-map>


    <script type="module">
      const [Map, BaseDynamicLayer] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/BaseDynamicLayer.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");


      // Create a subclass of BaseDynamicLayer
      const CustomWMSLayer = BaseDynamicLayer.createSubclass({
        properties: {
          mapUrl: null,
          mapParameters: null,
        },


        // Override the getImageUrl() method to generate URL
        // to an image for a given extent, width, and height.
        getImageUrl(extent, width, height) {
          const urlVariables = this._prepareQuery(this.mapParameters, extent, width, height);
          const queryString = this._joinUrlVariables(urlVariables);
          return this.mapUrl + "?" + queryString;
        },


        // Prepare query parameters for the URL to an image to be generated
        _prepareQuery(queryParameters, extent, width, height) {
          const wkid = extent.spatialReference.isWebMercator ? 3857 : extent.spatialReference.wkid;
          const replacers = {
            width: width,
            height: height,
            wkid: wkid,
            xmin: extent.xmin,
            xmax: extent.xmax,
            ymin: extent.ymin,
            ymax: extent.ymax,
          };


          const urlVariables = this._replace({}, queryParameters, replacers);
          return urlVariables;
        },


        // replace the url variables with the application provided values
        _replace: (urlVariables, queryParameters, replacers) => {
          Object.keys(queryParameters).forEach((key) => {
            urlVariables[key] = Object.keys(replacers).reduce((previous, replacerKey) => {
              return previous.replace("{" + replacerKey + "}", replacers[replacerKey]);
            }, queryParameters[key]);
          });


          return urlVariables;
        },


        // join the url parameters
        _joinUrlVariables: (urlVariables) => {
          return Object.keys(urlVariables).reduce((previous, key) => {
            return previous + (previous ? "&#x26;" : "") + key + "=" + urlVariables[key];
          }, "");
        },
      });
      // end of custom dynamic layer


      // create the custom WMS layer with url parameters
      const wmsLayer = new CustomWMSLayer({
        mapUrl: "https://geobretagne.fr/geoserver/cadastre/ows",
        mapParameters: {
          SERVICE: "WMS",
          REQUEST: "GetMap",
          FORMAT: "image/png",
          TRANSPARENT: "TRUE",
          STYLES: "",
          VERSION: "1.3.0",
          LAYERS: "CP.CadastralParcel",
          WIDTH: "{width}",
          HEIGHT: "{height}",
          CRS: "EPSG:{wkid}",
          BBOX: "{xmin},{ymin},{xmax},{ymax}",
        },


        minScale: 20000,
        title: "Cadastral Parcel",
      });


      // create a new instance of a map and add the WMS layer to it
      viewElement.map = new Map({
        basemap: "topo-vector",
        layers: [wmsLayer],
      });
    </script>
  </body>
</html>
```

