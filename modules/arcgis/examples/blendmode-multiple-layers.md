# Highlight feature with effects and blending

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/blendmode-multiple-layers/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Highlight feature with effects and blending | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
      #messageDiv {
        padding-left: 10px;
        padding-right: 10px;
      }
    </style>
  </head>


  <body>
    <arcgis-map center="2, 46" zoom="6">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <calcite-card slot="top-right">
        <b>Click on a country</b>
      </calcite-card>
    </arcgis-map>


    <script type="module">
      const [WebMap, VectorTileLayer, Graphic, FeatureLayer, GraphicsLayer, GroupLayer] = await $arcgis.import([
        "@arcgis/core/WebMap.js",
        "@arcgis/core/layers/VectorTileLayer.js",
        "@arcgis/core/Graphic.js",
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/layers/GraphicsLayer.js",
        "@arcgis/core/layers/GroupLayer.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");


      const map = new WebMap({
        basemap: {
          portalItem: {
            id: "f35ef07c9ed24020aadd65c8a65d3754", // modern antique vector tiles
          },
        },
      });
      const vtLayer = new VectorTileLayer({
        portalItem: {
          id: "2afe5b807fa74006be6363fd243ffb30", // gray vector tiles canvas
        },
      });
      const countries = new FeatureLayer({
        portalItem: {
          id: "53a1e68de7e4499cad77c80daba46a94", // boundaries of countries
        },
      });


      // This group layer groups the gray canvas vector tiles and
      // countries feature layer.
      // With destination-over blendMode, the background layer covers
      // the top layer. The top layer is put behind the destination layer.
      // So when the app starts, the basemap layer will be shown over this layer


      const groupLayer = new GroupLayer({
        layers: [vtLayer, countries],
        blendMode: "destination-over",
      });
      map.add(groupLayer);
      viewElement.map = map;




      let layerView, animation;
      // countryGraphicsLayer is added to the view's basemap.
      // It will contain black polygon covering the extent of the world
      // the country graphic will also be added to this layer when user clicks a country.
      // With destination-in blend mode, the contents of background layer is
      // kept where it overlaps with top layer. Everything else is made transparent.
      // In this case, the countryGraphicsLayer will be displayed underneath
      // modern antique vector tiles basemap.
      // The bloom effect will add a glow around the selected country.


      const countryGraphicsLayer = new GraphicsLayer({
        blendMode: "destination-in",
        effect: "bloom(200%)",
      });




      // Load the ground, basemap, and layers for the WebMap.
      await map.loadAll();
      // Limit how much the user can zoom out (i.e., the upper bound of the scale).
      viewElement.constraints.minScale = 147914381;
      // Make zooming continuous instead of snapping to each LOD.
      viewElement.constraints.snapToZoom = false;


      addWorld();
      map.basemap.baseLayers.getItemAt(1).blendMode = "multiply";
      // add the buffer graphicslayer to the basemap
      map.basemap.baseLayers.add(countryGraphicsLayer);
      // get a reference ot the countries featurelayer's layerview
      // layerview will be queried to get the intersecting country
      // when user clicks on the map
      layerView = await viewElement.whenLayerView(countries);


      const symbol = {
        type: "simple-fill",
        color: "white",
        outline: null,
      };




      // listen to the view's click event
      viewElement.addEventListener("arcgisViewClick", async (event) => {
        // query the countries featurelayer for a country that intersects the point
        // user clicked on
        const {
          features: [feature],
        } = await layerView.queryFeatures({
          geometry: event.detail.mapPoint,
          returnGeometry: true,
          maxAllowableOffset: 10000,
          outFields: ["*"],
        });
        countryGraphicsLayer.graphics.removeAll();
        animation &#x26;&#x26; animation.remove();
        let world = addWorld();
        // add the clicked country feature to the graphicslayer
        if (feature) {
          feature.symbol = symbol;
          countryGraphicsLayer.graphics.add(feature);
          // add a fade animation to show the highlight effect
          // for the selected country
          animation = fadeWorld(world);
          // zoom to the highlighted country
          viewElement.goTo(feature.geometry.clone(), { duration: 1000 });
        }
      });




      function addWorld(world) {
        world = new Graphic({
          geometry: {
            type: "extent",
            xmin: -180,
            xmax: 180,
            ymin: -90,
            ymax: 90,
          },
          symbol: {
            type: "simple-fill",
            color: "rgba(0, 0, 0, 1)",
            outline: null,
          },
        });
        countryGraphicsLayer.graphics.add(world);
        return world;
      }
      // add a fading animation when user clicks on a country
      function fadeWorld(world) {
        let timer;
        // requestAnimationFrame method specifies "frame" function
        // to perform an animation where the opacity of the world polygon graphic
        // decreased by 0.1 until it is 0 or completely transparent
        // then the animation is cancelled
        function frame() {
          const symbol = world.symbol.clone();
          symbol.color.a = Math.max(0, symbol.color.a - 0.1);
          world.symbol = symbol;
          if (symbol.color.a > 0) {
            timer = requestAnimationFrame(frame);
          }
        }
        frame();
        return {
          remove() {
            cancelAnimationFrame(timer);
          },
        };
      }
    </script>
  </body>
</html>
```

