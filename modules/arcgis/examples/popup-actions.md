# Popup actions

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/popup-actions/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Popup actions | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body,
      #viewDiv {
        height: 100%;
        margin: 0;
      }
    </style>
  </head>


  <body>
    <!-- Note: popup-component-enabled enables the Popup component (beta). See https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#popupComponentEnabled for details. -->
    <arcgis-map center="-117.08, 34.1" zoom="11" popup-component-enabled>
      <arcgis-zoom slot="top-left"></arcgis-zoom>
    </arcgis-map>
    <script type="module">
      const [Map, FeatureLayer, geodeticLengthOperator, reactiveUtils, PopupTemplate] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/geometry/operators/geodeticLengthOperator.js",
        "@arcgis/core/core/reactiveUtils.js",
        "@arcgis/core/PopupTemplate.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");
      /*************************************************************
       * The PopupTemplate content is the text that appears inside the
       * popup. Bracketed {fieldName} can be used to reference the value
       * of an attribute of the selected feature. HTML elements can be
       * used to provide structure and styles within the content.
       **************************************************************/


      // Create a custom action that measures the length of a line feature.
      const measureThisAction = {
        title: "Measure Length",
        id: "measure-this",
        icon: "measure",
      };
      // Create a FeatureLayer with a popupTemplate and custom action.
      const featureLayer = new FeatureLayer({
        url: "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/TrailRuns/FeatureServer/0",
        popupTemplate: {
          title: "Trail run",
          content: "{name}",
          // ADD the custom action to the popupTemplate.
          actions: [measureThisAction],
        },
      });
      // Create the map with the feature layer.
      viewElement.map = new Map({
        basemap: "topo-vector",
        layers: [featureLayer],
      });
      await viewElement.viewOnReady();
      // Event handler that fires each time an action is clicked.
      reactiveUtils.on(
        () => viewElement.popupElement,
        "arcgisTriggerAction",
        (event) => {
          // Execute the measureThis() function if the measure-this action is clicked.
          if (event.detail.action.id === "measure-this") {
            measureThis();
          }
        },
      );
      // Execute each time the "Measure Length" is clicked.
      async function measureThis() {
        const geom = viewElement.popupElement.selectedFeature.geometry;
        // Load the geodeticLengthOperator and calculate the feature's geometry in miles.
        if (!geodeticLengthOperator.isLoaded()) {
          await geodeticLengthOperator.load();
        }
        const initDistance = geodeticLengthOperator.execute(geom, {
          unit: "miles",
        });
        const distance = initDistance.toFixed(2);
        // Update the popup content to display the distance.
        viewElement.popupElement.selectedFeature.popupTemplate = new PopupTemplate({
          title: "Trail run",
          content: `{name} <div style='background-color:DarkGray;color:white'>Distance:${distance} miles</div>`,
          actions: [measureThisAction],
        });
      }


    </script>
  </body>
</html>
```

