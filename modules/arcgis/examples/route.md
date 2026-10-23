# Route with animated lines

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/route/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Route with animated lines | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body,
      #viewDiv {
        height: 100%;
        margin: 0;
      }


      #routePanel {
        width: 320px;
        --calcite-panel-space: var(--calcite-space-md);
      }


      #routeDescription {
        margin: 0;
        line-height: var(--calcite-font-line-height-relative-normal);
      }
    </style>
  </head>


  <body>
    <arcgis-map basemap="streets-navigation-vector" zoom="13" center="-117.195, 34.057">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <calcite-panel id="routePanel" slot="top-right" heading="Create a route">
        <p id="routeDescription">
          Click on the map to add stops. Each new stop calculates a route segment from the previous valid stop. If a
          stop is unreachable, the route will continue from the last valid point.
        </p>
        <calcite-button id="resetRouteButton" slot="footer" width="full">Reset route</calcite-button>
      </calcite-panel>
    </arcgis-map>


    <script type="module">
      const [Graphic, GraphicsLayer, route, RouteParameters, FeatureSet, CIMSymbol] = await $arcgis.import([
        "@arcgis/core/Graphic.js",
        "@arcgis/core/layers/GraphicsLayer.js",
        "@arcgis/core/rest/route.js",
        "@arcgis/core/rest/support/RouteParameters.js",
        "@arcgis/core/rest/support/FeatureSet.js",
        "@arcgis/core/symbols/CIMSymbol.js",
      ]);


      // Get a reference to the map component
      const viewElement = document.querySelector("arcgis-map");
      const resetRouteButton = document.querySelector("#resetRouteButton");


      // Wait for the view to be ready
      await viewElement.viewOnReady();


      // Point the URL to a valid routing service
      const routeUrl = "https://route-api.arcgis.com/arcgis/rest/services/World/Route/NAServer/Route_World";


      // The stops and route result will be stored in this layer
      const routeLayer = new GraphicsLayer();


      // Setup the route parameters
      const routeParams = new RouteParameters({
        // An authorization string used to access the routing service
        apiKey: "YOUR_ACCESS_TOKEN",
        stops: new FeatureSet(),
        outSpatialReference: {
          // autocasts as new SpatialReference()
          wkid: 3857,
        },
      });


      // Define the symbology used to display the stops
      const stopSymbol = {
        type: "simple-marker", // autocasts as new SimpleMarkerSymbol()
        style: "cross",
        size: 15,
        outline: {
          // autocasts as new SimpleLineSymbol()
          width: 4,
        },
      };


      // Define the symbology used to display the route
      const routeSymbol = new CIMSymbol({
        data: {
          type: "CIMSymbolReference",
          symbol: {
            type: "CIMLineSymbol",
            symbolLayers: [
              {
                type: "CIMVectorMarker",


                animations: [
                  {
                    // animations along a line are in beta
                    type: "CIMSymbolAnimationMoveAlongLine",
                    movementType: "Speed",
                    speed: 24, // in points per second
                    continuous: true,
                    animatedSymbolProperties: {
                      type: "CIMAnimatedSymbolProperties",
                      playAnimation: true,
                      repeatType: "Loop",
                      easing: "Linear",
                    },
                  },
                ],


                enable: true,
                colorLocked: true,
                anchorPointUnits: "Relative",
                dominantSizeAxis3D: "Y",
                size: 6,
                billboardMode3D: "FaceNearPlane",
                markerPlacement: {
                  type: "CIMMarkerPlacementAlongLineSameSize",
                  placePerPart: true,
                  angleToLine: true,
                  keepUpright: false,
                  endings: "WithHalfGap",
                  placementTemplate: [16],
                },
                frame: {
                  xmin: 0,
                  ymin: 0,
                  xmax: 17,
                  ymax: 17,
                },
                markerGraphics: [
                  {
                    type: "CIMMarkerGraphic",
                    geometry: {
                      rings: [
                        [
                          [13.36, 8.5],
                          [4.86, 17],
                          [3.64, 15.78],
                          [10, 9.45],
                          [10, 7.6],
                          [3.64, 1.21],
                          [4.86, 0],
                          [13.36, 8.5],
                        ],
                      ],
                    },
                    symbol: {
                      type: "CIMPolygonSymbol",
                      symbolLayers: [
                        {
                          type: "CIMSolidFill",
                          enable: true,
                          color: [255, 255, 255, 255],
                        },
                      ],
                    },
                  },
                ],
                scaleSymbolsProportionally: true,
                respectFrame: true,
              },
              {
                type: "CIMSolidStroke",
                enable: true,
                capStyle: "Round",
                joinStyle: "Round",
                miterLimit: 10,
                width: 6,
                color: [0, 122, 194, 255],
              },
            ],
          },
        },
      });


      // Add the route layer to the map
      viewElement.map.add(routeLayer);


      function resetRoute() {
        routeLayer.removeAll();
        routeParams.stops.features.length = 0;
      }


      resetRouteButton.addEventListener("click", resetRoute);




      // Listen for clicks on the view and perform a hit test on a feature layer
      // if this is the second click event, call the showRoute() function
      viewElement.addEventListener("arcgisViewClick", (event) => {
        // Add a point at the location of the map click
        const stop = new Graphic({
          geometry: event.detail.mapPoint,
          symbol: stopSymbol,
        });
        routeLayer.add(stop);
        // Execute the route if 2 or more stops are input
        routeParams.stops.features.push(stop);
        if (routeParams.stops.features.length >= 2) {
          route.solve(routeUrl, routeParams).then(showRoute);
        }
      });


      // Adds the solved route to the map as a graphic
      function showRoute(data) {
        const routeResult = data.routeResults[0].route;
        routeResult.symbol = routeSymbol;
        routeLayer.graphics.add(routeResult, 0);
      }


    </script>
  </body>
</html>
```

