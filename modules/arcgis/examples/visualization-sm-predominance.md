# Generate a predominance visualization

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/visualization-sm-predominance/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Generate a predominance visualization | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      calcite-shell-panel {
        --calcite-panel-space: 10px;
      }


      calcite-label {
        margin-top: 10px;
      }


      calcite-notice {
        margin-bottom: 10px;
      }
    </style>
  </head>


  <body>
    <calcite-shell>
      <arcgis-map center="-116.3126, 43.60703" zoom="11">
        <arcgis-zoom slot="top-left"></arcgis-zoom>
        <arcgis-legend slot="bottom-left" legend-style="card"></arcgis-legend>
      </arcgis-map>
      <calcite-shell-panel slot="panel-end">
        <calcite-panel>
          <calcite-notice open icon="information">
            <div slot="title">Predominant decade in which homes were built</div>
            <div slot="message">
              This map colors Census Block Groups by the most common decade in which homes were built.
              <b>At least two decades must be selected for visualization.</b>
              Click a start item, hold Shift, then click an end item to select or deselect multiple options.
            </div>
          </calcite-notice>


          <calcite-list id="field-list" label="Home construction decades" scale="s" selection-mode="multiple">
            <calcite-list-item value="ACSBLT1939" label="Before 1940" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1940" label="1940-1949" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1950" label="1950-1959" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1960" label="1960-1969" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1970" label="1970-1979" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1980" label="1980-1989" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1990" label="1990-1999" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT2000" label="2000-2009" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT2010" label="2010-2013" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT2014" label="After 2013" selected></calcite-list-item>
          </calcite-list>


          <calcite-label layout="inline-space-between">
            Scale symbols by total homes
            <calcite-checkbox id="include-size"></calcite-checkbox>
          </calcite-label>
          <calcite-label layout="inline-space-between">
            Adjust opacity by share in predominant decade
            <calcite-checkbox id="include-opacity"></calcite-checkbox>
          </calcite-label>
        </calcite-panel>
      </calcite-shell-panel>
    </calcite-shell>


    <script type="module">
      const [FeatureLayer, Map, predominanceRendererCreator, popupTemplateCreator] = await $arcgis.import([
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/Map.js",
        "@arcgis/core/smartMapping/renderers/predominance.js",
        "@arcgis/core/smartMapping/popup/templates.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");
      const fieldList = document.getElementById("field-list");
      const includeSizeCheckbox = document.getElementById("include-size");
      const includeOpacityCheckbox = document.getElementById("include-opacity");


      viewElement.constraints = {
        minScale: 600000,
      };


      const layer = new FeatureLayer({
        portalItem: {
          id: "e1f194d5f3184402a8a39b60b44693f4",
        },
        outFields: ["*"],
        title: "Boise Block Groups",
        opacity: 0.9,
      });


      const map = new Map({
        basemap: {
          portalItem: {
            id: "75a3ce8990674a5ebd5b9ab66bdab893",
          },
        },
        layers: [layer],
      });


      viewElement.map = map;
      await viewElement.viewOnReady();


      const applyRenderer = (response) => {
        layer.renderer = response.renderer;
        layer.legendEnabled = true;
        layer.opacity = 0.9;
        return layer;
      };


      const disapplyRenderer = () => {
        layer.legendEnabled = false;
        layer.opacity = 0;
      };




      /**
       * Generates a new predominance renderer based on the selected fields in the
       * list box. Returns a promise that resolves to an object containing the renderer.
       */
      const createPredominanceRenderer = () => {
        const fields = fieldList.selectedItems.map(({ value, label }) => {
          return {
            name: value,
            label,
          };
        });


        if (!fields.length) {
          return Promise.resolve(null);
        }


        const params = {
          view: viewElement.view,
          layer: layer,
          fields: fields,
          includeSizeVariable: includeSizeCheckbox.checked,
          includeOpacityVariable: includeOpacityCheckbox.checked,
          legendOptions: {
            title: "Most common decade in which homes were built",
          },
          sortBy: "value",
        };


        return predominanceRendererCreator.createRenderer(params);
      };






      // Creates a popup template only containing information related to the renderer
      const createPopupTemplate = async (layer) => {
        const response = await popupTemplateCreator.getTemplates({ layer: layer });
        const chartTemplate = response.secondaryTemplates.find(
          (template) => template.name === "predominant-category-chart",
        );
        layer.popupTemplate = chartTemplate.value;
      };




      const updateVisualization = async () => {
        if (fieldList.selectedItems.length < 2) {
          disapplyRenderer();
          return;
        }
        const rendererResponse = await createPredominanceRenderer();
        const layerResult = applyRenderer(rendererResponse);
        await createPopupTemplate(layerResult);
      };


      await updateVisualization();


      fieldList.addEventListener("calciteListChange", updateVisualization);
      includeSizeCheckbox.addEventListener("calciteCheckboxChange", updateVisualization);
      includeOpacityCheckbox.addEventListener("calciteCheckboxChange", updateVisualization);
    </script>
  </body>
</html>
```

