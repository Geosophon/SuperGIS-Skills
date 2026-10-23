# Geodetic distance and azimuth visualizer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/geodetic-distance-visualizer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Geodetic distance and azimuth visualizer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        margin: 0;
        height: 100%;
      }


      calcite-shell:not([calcite-hydrated]) {
        visibility: hidden;
      }


      calcite-shell-panel {
        --calcite-shell-panel-min-width: 250px;
        --calcite-shell-panel-width: 270x;
        --calcite-shell-panel-max-width: 40%;
      }


      calcite-label {
        display: block;
      }


      arcgis-sketch {
        display: none;
      }


      #spatialReferenceDisplay {
        display: block;
        font-size: 0.875rem;
        line-height: 1.3;
      }


      #spatialReferenceDisplay p {
        margin: 0.25rem;
      }


      .label-padding {
        margin: 0.25rem;
      }
    </style>
  </head>


  <body>
    <calcite-shell>
      <arcgis-map>
        <arcgis-zoom slot="top-left"></arcgis-zoom>
        <arcgis-sketch></arcgis-sketch>
      </arcgis-map>


      <calcite-shell-panel slot="panel-top" display-mode="float">
        <calcite-label class="label-padding" layout="inline">
          <span>Curve type:</span>
          <calcite-radio-button-group id="curveTypeSelector" layout="horizontal">
            <calcite-label layout="inline">
              <calcite-radio-button value="geodesic" checked="true"></calcite-radio-button>
              geodesic
            </calcite-label>
            <calcite-label layout="inline">
              <calcite-radio-button value="great-elliptic"></calcite-radio-button>
              great-elliptic
            </calcite-label>
            <calcite-label layout="inline">
              <calcite-radio-button value="normal-section"></calcite-radio-button>
              normal-section
            </calcite-label>
            <calcite-label layout="inline">
              <calcite-radio-button value="loxodrome"></calcite-radio-button>
              loxodrome
            </calcite-label>
          </calcite-radio-button-group>
        </calcite-label>


        <calcite-label class="label-padding" layout="inline">
          <span>Spatial Reference:</span>
          <calcite-dropdown width="m" type="hover">
            <calcite-button slot="trigger">WGS84 (wkid=4326)</calcite-button>
            <calcite-dropdown-group selection-mode="single">
              <calcite-dropdown-item>WGS84 (wkid=4326)</calcite-dropdown-item>
              <calcite-dropdown-item>Web Mercator (wkid=102100)</calcite-dropdown-item>
              <calcite-dropdown-item>World Robinson (wkid=54030)</calcite-dropdown-item>
              <calcite-dropdown-item>NAD83 / Arizona East (wkid=2222)</calcite-dropdown-item>
              <calcite-dropdown-item>Goode Homolosine (wkid=54052)</calcite-dropdown-item>
              <calcite-dropdown-item>North Pole Azimuthal Equidistant (wkid=102016)</calcite-dropdown-item>
              <calcite-dropdown-item>Spilhaus (wkid=54099)</calcite-dropdown-item>
              <calcite-dropdown-item>World Eckert I (wkid=54015)</calcite-dropdown-item>
            </calcite-dropdown-group>
          </calcite-dropdown>
        </calcite-label>


        <p class="label-padding">
          Note: with the exception of loxodrome (AKA
          <a href="https://support.esri.com/en-us/gis-dictionary/rhumb-line">rhumb line</a>), all curves are
          approximations to an exact geodesic.
        </p>
      </calcite-shell-panel>
    </calcite-shell>


    <script type="module">
      const [
        TextSymbol,
        SpatialReference,
        Extent,
        Multipoint,
        Point,
        Polyline,
        Polygon,
        FeatureLayer,
        GraphicsLayer,
        Graphic,
        geodeticDensifyOperator,
        geodeticUtilsOperator,
        projectOperator,
        reactiveUtils,
        promiseUtils,
      ] = await $arcgis.import([
        "@arcgis/core/symbols/TextSymbol.js",
        "@arcgis/core/geometry/SpatialReference.js",
        "@arcgis/core/geometry/Extent.js",
        "@arcgis/core/geometry/Multipoint.js",
        "@arcgis/core/geometry/Point.js",
        "@arcgis/core/geometry/Polyline.js",
        "@arcgis/core/geometry/Polygon.js",
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/layers/GraphicsLayer.js",
        "@arcgis/core/Graphic.js",
        "@arcgis/core/geometry/operators/geodeticDensifyOperator.js",
        "@arcgis/core/geometry/operators/geodeticUtilsOperator.js",
        "@arcgis/core/geometry/operators/projectOperator.js",
        "@arcgis/core/core/reactiveUtils.js",
        "@arcgis/core/core/promiseUtils.js",
      ]);


      let current;


      // Query UI elements
      const viewElement = document.querySelector("arcgis-map");
      const curveTypeSelector = document.querySelector("calcite-radio-button-group");
      const spatialReferenceSelector = document.querySelector("calcite-dropdown");
      const sketch = document.querySelector("arcgis-sketch");


      // construct graphics
      const densifiedLine = new Graphic({
        symbol: { type: "simple-marker", color: "#000080", size: 4, outline: null },
      });


      const geodeticLineAndCrossHairs = new Graphic({ symbol: { type: "simple-line", color: "#000080" } });


      const seas = new Graphic({
        symbol: { type: "simple-fill", color: [0, 0, 150, 0.25], outline: null },
        geometry: new Extent({ xmin: -180, xmax: 180, ymin: -90, ymax: 90 }),
      });


      const azimuthArcs = new Graphic({
        symbol: {
          type: "simple-fill",
          color: [102, 178, 255, 0.6],
          outline: { type: "simple-line", color: [0, 64, 128, 0.8] },
        },
      });


      const textGraphics = Object.fromEntries(
        ["distance", "azimuth12", "azimuth21"].map((key) => [
          key,
          new Graphic({ symbol: { type: "text", color: "white", backgroundColor: [0, 64, 128, 0.8] } }),
        ]),
      );


      // Initialize sketch layer with the two endpoints which the user can drag around
      await viewElement.viewOnReady();


      sketch.layer.graphics.addMany(
        [
          new Point({ x: -122.33, y: 47.61 }), // Seattle
          new Point({ x: -74.01, y: 40.71 }), // New York
        ].map(
          (point) =>
            new Graphic({
              geometry: point,
              symbol: {
                type: "simple-marker",
                color: "black",
                size: 12,
              },
            }),
        ),
      );


      // Set up other map layers
      viewElement.map.layers.addMany(
        [
          new GraphicsLayer({ graphics: [seas] }),
          new FeatureLayer({
            url: "https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/World_Countries/FeatureServer/0",
            renderer: {
              type: "simple",
              symbol: { type: "simple-fill", color: [100, 150, 0, 0.5] },
            },
          }),
          new GraphicsLayer({
            graphics: [geodeticLineAndCrossHairs, densifiedLine, azimuthArcs, ...Object.values(textGraphics)],
          }),
        ],
        0,
      );


      // Load geometry operators
      await Promise.all([geodeticDensifyOperator.load(), geodeticUtilsOperator.load(), projectOperator.load()]);
      // zoom to a comfortable view of those points
      await goToPoints();
      updateGraphics();


      // Wire up event handlers to update graphics
      sketch.addEventListener("arcgisUpdate", promiseUtils.debounce(updateGraphics));


      curveTypeSelector.addEventListener("calciteRadioButtonGroupChange", () => {
        const previous = { ...current };
        if (!previous) return;
        updateGraphics();


        for (const [name, { symbol }] of Object.entries(textGraphics)) {
          const diff = (current[name] - previous[name]).toFixed(3);
          symbol.text += ` (${diff[0] === "-" ? "" : "+"}${diff}${name === "distance" ? "m" : "°"})`;
        }
      });


      spatialReferenceSelector.addEventListener("calciteDropdownSelect", async () => {
        const { innerText } = spatialReferenceSelector.selectedItems[0];
        spatialReferenceSelector.querySelector("calcite-button").innerText = innerText;
        const wkid = parseInt(innerText.match(/.* \(wkid=(\d+)\)/)[1]);
        viewElement.spatialReference = new SpatialReference({ wkid });


        // Wait for the view to finish loading to the new spatial reference before projecting points and going to them
        await viewElement.viewOnReady();
        await goToPoints();


        updateGraphics();
      });


      // Creates a polyline from the two sketch point graphics and returns it along with the two end points for convenience.
      function createPolyline() {
        const [p1, p2] = sketch.layer.graphics.map((g) => projectOperator.execute(g.geometry, SpatialReference.WGS84));


        const line = new Polyline({
          paths: [
            [
              [p1.x, p1.y],
              [p2.x, p2.y],
            ],
          ],
        });


        return {
          line,
          p1: p1,
          p2: p2,
        };
      }


      // Zoom to the extent containing both sketch points by projecting their
      // WGS84 extent to the current map spatial reference.
      async function goToPoints() {
        const { line } = createPolyline();
        const projectedExtent = projectOperator.execute(line.extent, viewElement.spatialReference);


        await viewElement.goTo(projectedExtent?.expand(1.5));
      }


      function updateGraphics() {
        try {
          const { line, p1, p2 } = createPolyline();
          const curveType = curveTypeSelector.selectedItem.value;
          current = geodeticUtilsOperator.calculateDistanceAndAzimuth(p1, p2, { curveType });


          const maxSegmentLength = current.distance / 32;
          const { paths } = geodeticDensifyOperator.execute(line, maxSegmentLength, { curveType });
          densifiedLine.geometry = new Multipoint({ points: paths.flat() });


          geodeticLineAndCrossHairs.geometry = new Polyline({
            paths: [
              ...paths,
              // decorate the two points with NorthSouth and EastWest crosshairs
              range(-180, 180).map((a) => [p1.x, p1.y + a]),
              range(-180, 180).map((a) => [p2.x, p2.y + a]),
              range(-180, 180).map((a) => [p1.x + a, p1.y]),
              range(-180, 180).map((a) => [p2.x + a, p2.y]),
            ],
          });


          // Update text graphic showing current distance
          textGraphics.distance.symbol.text = `${(current.distance / 1_000).toFixed(3)} km`;
          textGraphics.distance.geometry = geodeticUtilsOperator.pointFromDistance(
            p1,
            current.distance / 2,
            current.azimuth12,
            {
              curveType,
            },
          );


          // Update arcs and text graphics showing current azimuths
          const arcs = new Polygon({ rings: [] });
          for (const name of ["azimuth12", "azimuth21"]) {
            const azimuth = current[name];


            const center = name === "azimuth12" ? p1 : p2;
            const radius = current.distance / 8;


            arcs.rings.push([
              [center.x, center.y],
              ...range(0, azimuth).map((a) => {
                const { x, y } = geodeticUtilsOperator.pointFromDistance(center, radius, a, { curveType });
                return [x, y];
              }),
              [center.x, center.y],
            ]);


            const graphic = textGraphics[name];
            graphic.geometry = geodeticUtilsOperator.pointFromDistance(center, radius, azimuth / 2, { curveType });
            graphic.symbol.text = `${Math.round(azimuth)}°`;
          }


          azimuthArcs.geometry = geodeticDensifyOperator.execute(arcs, maxSegmentLength, { curveType });
        } catch (e) {
          console.error("Error while updating graphics:", e);
        }
      }


      // Returns N evenly spaced values from stop to start (inclusive)
      // The default N is 64.
      function range(start, stop, N = 64) {
        return Array(N)
          .fill(0)
          .map((_, i) => {
            const t = i / (N - 1);
            return t * start + (1 - t) * stop;
          });
      }
    </script>
  </body>
</html>
```

