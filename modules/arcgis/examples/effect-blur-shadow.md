# Highlight a country with an effect

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/effect-blur-shadow/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Highlight a country with an effect | Sample | ArcGIS Maps SDK for JavaScript</title>
    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      #messageDiv {
        background-color: white;
        box-shadow: 0 1px 2px rgb(0 0 0 / 30%);
        padding: 0 10px;
        font-size: 18px;
      }
    </style>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>
  </head>


  <body>
    <arcgis-map zoom="6" center="2, 46" popup-disabled>
      <div id="messageDiv" slot="top-right">Click on a country</div>
    </arcgis-map>


    <script type="module">
      const [Map, TileLayer, FeatureLayer, GraphicsLayer, GroupLayer] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/TileLayer.js",
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/layers/GraphicsLayer.js",
        "@arcgis/core/layers/GroupLayer.js",
      ]);


      const worldImagery = new TileLayer({
        portalItem: {
          id: "10df2279f9684e4a9f6a7f08febac2a9", // world imagery
        },
      });
      worldImagery.when(() => {
        worldImagery.sublayers.forEach((layer) => {
          if (layer.popupEnabled === true) {
            layer.popupEnabled = false;
          }
        });
      });


      // this layer is only used to query for the intersecting country when the map is clicked
      const countries = new FeatureLayer({
        portalItem: {
          id: "53a1e68de7e4499cad77c80daba46a94",
        },
      });


      // clicked country feature will be added to this layer
      const graphicsLayer = new GraphicsLayer({
        blendMode: "destination-in",
        title: "layer",
      });


      const tileLayer = new TileLayer({
        portalItem: {
          // bottom layer in the group layer
          id: "10df2279f9684e4a9f6a7f08febac2a9", // world imagery
        },
      });
      tileLayer.when(() => {
        tileLayer.sublayers.forEach((layer) => {
          if (layer.popupEnabled === true) {
            layer.popupEnabled = false;
          }
        });
      });


      // this grouplayer has two layers
      // destination-in blendMode set on the graphics layer
      // country from the world imagery layer will show when user clicks on a country
      const groupLayer = new GroupLayer({
        layers: [
          tileLayer,
          // world imagery layer will show where it overlaps with the graphicslayer
          graphicsLayer,
        ],
        opacity: 0, // initially this layer will be transparent
      });


      const map = new Map({
        layers: [worldImagery, groupLayer],
      });


      const viewElement = document.querySelector("arcgis-map");
      viewElement.map = map;
      viewElement.constraints = {
        snapToZoom: false,
        minScale: 147914381,
      };


      await viewElement.viewOnReady();


      const query = {
        geometry: viewElement.center,
        returnGeometry: true,
        outFields: ["*"],
      };
      await highlightCountry(query, viewElement.center);


      // listen to the view's click event
      viewElement.addEventListener("arcgisViewClick", async (event) => {
        const query = {
          geometry: event.detail.mapPoint,
          returnGeometry: true,
          outFields: ["*"],
        };
        await highlightCountry(query, query.geometry);
      });


      async function highlightCountry(query, zoomGeometry) {
        // country symbol - when user clicks on a country
        // we will query the country from the countries featurelayer
        // add the country feature to the graphics layer.
        const symbol = {
          type: "simple-fill",
          color: "rgba(255, 255, 255, 1)",
          outline: null,
        };


        // query the countries layer for a country that intersects the clicked point
        const {
          features: [feature],
        } = await countries.queryFeatures(query);
        // user clicked on a country and the feature is returned
        if (feature) {
          graphicsLayer.graphics.removeAll();
          feature.symbol = symbol;
          // add the country to the graphics layer
          graphicsLayer.graphics.add(feature);
          // zoom to the highlighted country
          await viewElement.goTo({ target: feature.geometry.extent.clone().expand(1.5) }, { duration: 1000 });
          // blur the world imagery basemap so that the clicked country can be highlighted
          worldImagery.effect = "blur(8px) brightness(1.2) grayscale(0.8)";
          // set the group layer transparency to 1.
          // also increase the layer brightness and add drop-shadow to make the clicked country stand out.
          groupLayer.effect = "brightness(1.5) drop-shadow(0, 0px, 12px)";
          groupLayer.opacity = 1;
        }
        // did not click on a country. remove effects
        else {
          worldImagery.effect = null;
          groupLayer.effect = null;
        }
      }
    </script>
  </body>
</html>
```

