# GraphicsLayer with visibilityTimeExtent

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-graphics-visibilitytimeextent/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>GraphicsLayer with visibilityTimeExtent | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      #titleDiv {
        background: #ffffff;
        padding: 5px;
        font-size: 1.1rem;
      }
    </style>
  </head>


  <body>
    <arcgis-map center="-122.7798, 38.6837" zoom="11">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-time-slider slot="bottom-left" mode="instant" time-visible play-rate="2000" loop> </arcgis-time-slider>
      <div id="titleDiv" slot="top-right">Kincade fire perimeters</div>
    </arcgis-map>


    <script type="module">
      const [
        Map,
        Basemap,
        FeatureLayer,
        TileLayer,
        GraphicsLayer,
        SimpleRenderer,
        SimpleFillSymbol,
        FeatureFilter,
        TimeExtent,
        Graphic,
        TextSymbol,
        centroidOperator,
      ] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/Basemap.js",
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/layers/TileLayer.js",
        "@arcgis/core/layers/GraphicsLayer.js",
        "@arcgis/core/renderers/SimpleRenderer.js",
        "@arcgis/core/symbols/SimpleFillSymbol.js",
        "@arcgis/core/layers/support/FeatureFilter.js",
        "@arcgis/core/time/TimeExtent.js",
        "@arcgis/core/Graphic.js",
        "@arcgis/core/symbols/TextSymbol.js",
        "@arcgis/core/geometry/operators/centroidOperator.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");
      const timeSlider = document.querySelector("arcgis-time-slider");


      // Firefly Imagery Hybrid
      const basemap = new Basemap({
        baseLayers: [
          new TileLayer({
            url: "https://fly.maptiles.arcgis.com/arcgis/rest/services/World_Imagery_Firefly/MapServer",
          }),
        ],
      });


      viewElement.map = new Map({
        basemap,
      });


      // Center around Sonoma County and lock the map extent and scale.
      viewElement.constraints = {
        minZoom: 11,
        maxZoom: 11,
        geometry: {
          type: "extent",
          xmax: -13633120.623372689,
          xmin: -13702449.008027252,
          ymax: 4708568.6044162195,
          ymin: 4644361.5006567575,
          spatialReference: {
            wkid: 102100,
          },
        },
      };


      // Kincade fire perimeters feature layer.
      const featureLayer = new FeatureLayer({
        portalItem: {
          id: "39a2d42542f74e858cb92bb81adee4dc",
        },
        outFields: ["*"],
        renderer: new SimpleRenderer({
          symbol: new SimpleFillSymbol({
            color: "#FAD0C6",
            outline: {
              color: "#520B02",
              width: "2px",
            },
          }),
        }),
        effect: "brightness(600%)",
        blendMode: "overlay",
      });
      viewElement.map.add(featureLayer);


      await viewElement.viewOnReady();
      const layerView = await viewElement.whenLayerView(featureLayer);




      // Store the unique recorded dates from the Kincade fire perimeters.
      const dates = [];


      // Query the perimeters in recorded date order.
      const query = featureLayer.createQuery();
      query.orderByFields = ["recordedDate"];


      const queryResult = await featureLayer.queryFeatures(query);


      // Create a dated GraphicsLayer and note label for each perimeter.
      queryResult.features.forEach((feature, i) => {
        const date = new Date(feature.attributes.recordedDate);
        const notes = feature.attributes.Notes;
        const centroid = centroidOperator.execute(feature.geometry);


        // Label each perimeter with its notes attribute.
        const graphic = new Graphic({
          geometry: {
            type: "point",
            x: centroid.x,
            y: centroid.y,
            spatialReference: {
              wkid: 102100,
            },
          },
          attributes: {
            acres: feature.attributes.gisacres,
            start: new Date(feature.attributes.recordedData),
          },
          symbol: new TextSymbol({
            text: notes,
            color: "black",
            xoffset: 50,
            yoffset: 10,
            lineWidth: 200,
            horizontalAlignment: "left",
            backgroundColor: "white",
            font: {
              size: 12,
              family: "sans-serif",
            },
          }),
        });


        // Show each graphics layer only for its recorded date.
        const glayer = createGraphicsLayer(date, i);
        glayer.add(graphic);
        viewElement.map.add(glayer);


        if (!dates.some((d) => d.getTime() === date.getTime())) {
          dates.push(date);
        }
      });






      // Set the time slider stops and initial time extent.
      timeSlider.stops = { dates };
      timeSlider.fullTimeExtent = new TimeExtent({
        start: dates[0],
        end: dates[dates.length - 1],
      });
      timeSlider.timeExtent = new TimeExtent({
        start: dates[0],
        end: dates[0],
      });




      // Update the fire perimeter effect when the selected time changes.
      timeSlider.addEventListener("arcgisPropertyChange", (event) => {
        if (event.detail.name === "timeExtent") {
          updateFeatureEffect();
        }
      });
      updateFeatureEffect();


      function updateFeatureEffect() {
        // Convert the selected start time to a timestamp for the layer filter.
        const start = timeSlider.timeExtent.start.toISOString().replace("T", " ").substring(0, 19);


        // Show only the fire perimeters recorded on the selected date.
        const where = `recordedDate = TIMESTAMP '${start}'`;
        layerView.featureEffect = {
          filter: new FeatureFilter({
            where,
          }),
          includedEffect: "drop-shadow(3px, 3px, 4px) hue-rotate(270deg)",
          excludedEffect: "grayscale(80%) opacity(0%)",
        };
      }




      // Create a GraphicsLayer that is visible only for one date.
      function createGraphicsLayer(date, index) {
        const graphicsLayer = new GraphicsLayer();
        graphicsLayer.id = `graphicsLayer${index}`;


        graphicsLayer.visibilityTimeExtent = {
          start: date,
          end: date,
        };
        return graphicsLayer;
      }


    </script>
  </body>
</html>
```

