# Generate a dot density visualization

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/visualization-sm-dotdensity/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Generate a dot density visualization | Sample | ArcGIS Maps SDK for JavaScript</title>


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
        margin-top: 15px;
      }
    </style>
  </head>


  <body>
    <calcite-shell>
      <arcgis-map center="-122.35011, 37.67181" item-id="3582b744bba84668b52a16b0b6942544" zoom="9">
        <arcgis-zoom slot="top-left"></arcgis-zoom>
        <arcgis-legend slot="bottom-left"></arcgis-legend>
      </arcgis-map>
      <calcite-shell-panel slot="panel-end">
        <calcite-panel>
          <div slot="header-content">
            <h3>Decade in which homes were built</h3>
            This map randomly places dots within Census Block Groups based on the number of homes built within the area.
            <b>Click a start item, hold Shift, then click an end item to select or deselect multiple options.</b>
          </div>


          <calcite-list id="field-list" label="Home construction decades" selection-mode="multiple">
            <calcite-list-item value="ACSBLT1939" label="Before 1940" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1940" label="1940-1949" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1950" label="1950-1959" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1960" label="1960-1969" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1970" label="1970-1979" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1980" label="1980-1989" selected></calcite-list-item>
            <calcite-list-item value="ACSBLT1990" label="1990-1999" selected></calcite-list-item>
            <calcite-list-item
              value="$feature.ACSBLT2000 + $feature.ACSBLT2010 + $feature.ACSBLT2014"
              label="After 2000"
              selected
            ></calcite-list-item>
          </calcite-list>


          <calcite-label>
            Color Scheme:
            <calcite-select id="color-schemes"></calcite-select>
          </calcite-label>
        </calcite-panel>
      </calcite-shell-panel>
    </calcite-shell>


    <script type="module">
      const [FeatureLayer, dotDensityRendererCreator, dotDensitySymbology, popupTemplateCreator] = await $arcgis.import(
        [
          "@arcgis/core/layers/FeatureLayer.js",
          "@arcgis/core/smartMapping/renderers/dotDensity.js",
          "@arcgis/core/smartMapping/symbology/dotDensity.js",
          "@arcgis/core/smartMapping/popup/templates.js",
        ],
      );


      const viewElement = document.querySelector("arcgis-map");
      const fieldList = document.getElementById("field-list");
      const schemesList = document.getElementById("color-schemes");
      await viewElement.viewOnReady();


      const layer = new FeatureLayer({
        portalItem: {
          id: "478888c07fe14d9b87e33d4708417c95",
        },
        title: "Decade in which homes were built",
        opacity: 0.01,
      });


      viewElement.map.add(layer);


      const applyRenderer = (response) => {
        layer.renderer = response.renderer;
        layer.legendEnabled = true;
        layer.opacity = 1;
        return layer;
      };


      const disapplyRenderer = () => {
        layer.legendEnabled = false;
        layer.opacity = 0;
      };


      // Creates a popup template only containing information related to the renderer
      const createPopupTemplate = async (layer) => {
        const popupTemplates = await popupTemplateCreator.getTemplates({ layer });
        const orderedListTemplate = popupTemplates.secondaryTemplates.find(
          (template) => template.name === "dot-density-categories-list",
        ).value;
        orderedListTemplate.title = "Most common decade for home construction";
        layer.popupTemplate = orderedListTemplate;
      };


      // create an input list for the user to change the color scheme
      const getSchemes = () => {
        const dotDensitySchemes = dotDensitySymbology.getSchemes({
          basemap: viewElement.basemap,
          numColors: 8,
        });


        let allSchemes = [dotDensitySchemes.primaryScheme].concat(dotDensitySchemes.secondarySchemes);


        allSchemes.forEach((scheme, i) => {
          const option = document.createElement("calcite-option");
          option.value = scheme.name;
          option.textContent = scheme.name;
          if (scheme.name === "Sunset Fade") {
            option.setAttribute("selected", "");
          }
          schemesList.appendChild(option);
        });
        allSchemes = null;
      };


      // indicates whether the input string
      // has the $feature Arcade profile variable
      const isArcade = (stringValue) => {
        return stringValue.indexOf("$feature") !== -1;
      };


      /**
       * Generates a new dot density renderer based on the selected fields in the
       * list box. Returns a promise that resolves to an object containing the renderer.
       */
      const createRenderer = () => {
        const fields = fieldList.selectedItems.map(({ value, label }) => {
          return {
            field: isArcade(value) ? null : value,
            valueExpression: isArcade(value) ? value : null,
            valueExpressionTitle: isArcade(value) ? label : null,
            label,
          };
        });


        const params = {
          view: viewElement.view,
          layer: layer,
          attributes: fields,
          legendOptions: {
            unit: "homes",
          },
          // Uses the scheme selected by the user
          dotDensityScheme: dotDensitySymbology.getSchemeByName({
            basemap: viewElement.basemap,
            numColors: fields.length,
            name: schemesList.value,
          }),
        };


        return dotDensityRendererCreator.createRenderer(params);
      };


      await getSchemes();
      const rendererResponse = await createRenderer();
      const layerResult = await applyRenderer(rendererResponse);
      await createPopupTemplate(layerResult);


      // Create new renderer with new dot value each time the user changes their input
      fieldList.addEventListener("calciteListChange", async (event) => {
        if (!fieldList.selectedItems.length) {
          disapplyRenderer();
          return;
        }
        const rendererResponse = await createRenderer();
        const layerResult = await applyRenderer(rendererResponse);
        await createPopupTemplate(layerResult);
      });


      schemesList.addEventListener("calciteSelectChange", async (event) => {
        if (fieldList.selectedItems.length) {
          const rendererResponse = await createRenderer();
          await applyRenderer(rendererResponse);
        }
      });
    </script>
  </body>
</html>
```

