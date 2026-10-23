# OGCFeatureLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-ogcfeaturelayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>OGCFeatureLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      #navaid-filter-label {
        padding: 15px;
      }
    </style>
  </head>


  <body>
    <arcgis-map center="-8.9624771, 41.7458514" zoom="10">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-legend slot="top-right"></arcgis-legend>
      <arcgis-expand group="top-left" slot="top-left" expand-icon="filter" id="filter-expand" expanded>
        <calcite-label id="navaid-filter-label">
          Filter by the type of navigational aid
          <calcite-select id="navaid-filter">
            <calcite-option value="" selected>All</calcite-option>
            <calcite-option value="Buoy">Buoy</calcite-option>
            <calcite-option value="Ocean Data Acquisition System"> Ocean Data Acquisition System </calcite-option>
            <calcite-option value="Raised Light Structure">Raised Light Structure</calcite-option>
            <calcite-option value="WindFloat">WindFloat</calcite-option>
          </calcite-select>
        </calcite-label>
      </arcgis-expand>
      <arcgis-popup slot="popup" dock-enabled></arcgis-popup>
    </arcgis-map>


    <script type="module">
      const [Map, OGCFeatureLayer] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/OGCFeatureLayer.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");
      const popupElement = document.querySelector("arcgis-popup");
      const navaidFilter = document.getElementById("navaid-filter");
      const filterExpand = document.getElementById("filter-expand");


      // Define style URLs for symbols.
      const shapeStyleUrl = "https://cdn.arcgis.com/sharing/rest/content/items/a63b3a4631ae41d4a1bc3ba6d9c85bfe/data";
      const nauticalStyleUrl =
        "https://cdn.arcgis.com/sharing/rest/content/items/36359a4a8f3143b6bf44d5688e007900/data";


      // Generate an Arcade expression or an object SQL WHERE clauses.
      const getRules = (expression) => {
        const title = expression ? "Lower(DefaultValue($feature.title, ''))" : "LOWER(title)";
        const desc = expression ? "Lower(DefaultValue($feature.desc, ''))" : "LOWER(desc)";


        // Create an object of either Arcade conditionals or SQL WHERE clauses.
        const rules = expression
          ? {
              "Buoy": `Find('boia', ${title}) > -1`,
              "Ocean Data Acquisition System": `Find('odas', ${title}) > -1`,
              "Raised Light Structure": `Find('coluna', ${desc}) > -1 || Find('torre', ${desc}) > -1 || Find('lanterna', ${desc}) > -1 || Find('poste', ${desc}) > -1`,
              "WindFloat": `Find('windfloat', ${title}) > -1 || Find('wfa', ${title}) > -1`,
            }
          : {
              "Buoy": `${title} LIKE '%boia%'`,
              "Ocean Data Acquisition System": `${title} LIKE '%odas%'`,
              "Raised Light Structure": `(${desc} LIKE '%coluna%' OR ${desc} LIKE '%torre%' OR ${desc} LIKE '%lanterna%' OR ${desc} LIKE '%poste%')`,
              "WindFloat": `(${title} LIKE '%windfloat%' OR ${title} LIKE '%wfa%')`,
            };


        // Combine each Arcade Find(...) conditional into a single When(...) expression.
        const valueExpression = `When( ${Object.entries(rules)
          .map(([name, rule]) => `${rule}, '${name}'`)
          .join(", ")}, 'Other' )`;


        // Return either a single Arcade expression or an object of SQL WHERE clauses.
        return expression ? valueExpression : rules;
      };


      const valueExpression = getRules(true); // Store the Arcade expression for the UniqueValueRenderer.
      const sqlWhereClauses = getRules(false); // Store the object of SQL WHERE clauses for the FeatureEffect filter.




      // Create the layer with a renderer and popup configuration.
      const layer = new OGCFeatureLayer({
        url: "https://ogcapi.hidrografico.pt", // This service hosts Portuguese maritime navigational aid data.
        collectionId: "aton", // Set the unique ID of the desired data set.
        renderer: {
          type: "unique-value", // autocasts as new UniqueValueRenderer()
          valueExpression,
          // Define a unique WebStyleSymbol for each navigational aid type.
          uniqueValueInfos: [
            {
              value: "Buoy",
              symbol: { type: "web-style", styleUrl: shapeStyleUrl, name: "Circle 3_Shapes_3" },
            },
            {
              value: "Ocean Data Acquisition System",
              symbol: { type: "web-style", styleUrl: shapeStyleUrl, name: "Rectangle" },
            },
            {
              value: "Raised Light Structure",
              symbol: { type: "web-style", styleUrl: nauticalStyleUrl, name: "Lighthouse 1" },
            },
            {
              value: "WindFloat",
              symbol: { type: "web-style", styleUrl: shapeStyleUrl, name: "Triangle 3_Shapes_3" },
            },
            {
              value: "Other",
              symbol: { type: "web-style", styleUrl: shapeStyleUrl, name: "asterisk " },
            },
          ],
        },
        popupTemplate: {
          title: "{title}",
          content: [
            // Detail the feature using dynamic Arcade expressions.
            {
              type: "text",
              text: `This structure is {expression/altitude} meters above sea level and {expression/height} meters tall.`,
            },
            // Display key feature attributes in tabular format.
            {
              type: "fields",
              fieldInfos: [
                { fieldName: "no_nac", label: "National Number" },
                { fieldName: "desc", label: "Original Description (Portuguese)" },
                { fieldName: "foto_url", label: "Photo URL" },
              ],
            },
          ],
          // Assign "unknown" to nullish attributes to prevent blank spots in the popup introduction.
          expressionInfos: [
            { name: "altitude", expression: "DefaultValue($feature.alt_m, 'unknown')" },
            { name: "height", expression: "DefaultValue($feature.hgt_m, 'unknown')" },
          ],
        },
        // Provide copyright information for the data source.
        copyright: "<a href='https://www.hidrografico.pt/' target='_blank'>Instituto Hidrográfico</a>",
      });




      // Instantiate a map to load the basemap and operational layers in parallel.
      const map = new Map({ basemap: "gray-vector", layers: [layer] });
      viewElement.map = map;


      const layerView = await viewElement.whenLayerView(layer);


      // Show the dock-enabled popup in the bottom right at all viewport sizes and disable undocking.
      popupElement.dockOptions = {
        position: "bottom-right",
        breakpoint: false,
        buttonEnabled: false,
      };




      // Handle changes to the navigational aid dropdown.
      const applyFeatureEffect = async ({ target: { value } }) => {
        popupElement.open = false;


        if (!value) {
          layerView.featureEffect = null; // Clear the filter.
          return;
        }


        // Lower the opacity on all features that don't match the selected navigational aid.
        layerView.featureEffect = {
          filter: { where: sqlWhereClauses[value] },
          excludedEffect: "opacity(20%)",
        };
      };




      navaidFilter.addEventListener("calciteSelectChange", applyFeatureEffect);
    </script>
  </body>
</html>
```

