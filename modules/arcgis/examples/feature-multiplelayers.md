# Feature component - Query graphics from multiple layers

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/feature-multiplelayers/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Feature component - Query graphics from multiple layers | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
    </style>
  </head>


  <body>
    <calcite-shell>
      <calcite-shell-panel id="shell-panel" slot="panel-start" width-scale="l">
        <calcite-block
          heading="Display Feature components for different layers"
          description="This map has a combination of an imagery layer and a feature layer. All of the layers have an associated popup template. Click on the map to access these individual layers and their respective details."
        ></calcite-block>
        <calcite-panel id="panel"></calcite-panel>
      </calcite-shell-panel>
      <arcgis-map item-id="bad7aec9c85040b882de64b8224f174c" center="-118.91, 34.12" , zoom="11" popup-disabled>
        <arcgis-zoom slot="top-left"></arcgis-zoom>
        <arcgis-expand slot="bottom-right" mode="floating">
          <arcgis-legend></arcgis-legend>
        </arcgis-expand>
      </arcgis-map>
    </calcite-shell>
    <script type="module">
      const [Handles, reactiveUtils] = await $arcgis.import([
        "@arcgis/core/core/Handles.js",
        "@arcgis/core/core/reactiveUtils.js",
      ]);
      const highlightHandles = new Handles();
      let layerBlockArray = [];
      let layerViews = [];
      const panel = document.getElementById("panel");
      const viewElement = document.querySelector("arcgis-map");
      await viewElement.viewOnReady();
      // When view is ready
      viewElement.map.layers.forEach(async (layer) => {
        await layer.load();
        // Create a new Calcite block for each layer and add to an array to access later.
        const layerBlock = document.createElement("calcite-block");
        layerBlock.id = layer.title;
        layerBlock.heading = layer.title;
        layerBlock.expanded = true;
        layerBlock.hidden = true;
        layerBlockArray.push(layerBlock);
        // Create an array of layerViews to be able to highlight selected features.
        if (layer.type === "feature") {
          const layerView = await viewElement.whenLayerView(layer);
          layerViews.push(layerView);
        }
      });


      // On map component click, first remove all the previously added features (if any).
      reactiveUtils.on(
        () => viewElement,
        "arcgisViewClick",
        async (event) => {
          // Remove any existing highlighted features
          highlightHandles.removeAll();
          // Clear previous results and hide all layer blocks.
          panel.replaceChildren();
          layerBlockArray.forEach((block) => {
            block.hidden = true;
            while (block.lastElementChild) {
              block.removeChild(block.lastElementChild);
            }
          });
          // Call fetchPopupFeatures and pass in the click event location.
          const generator = await viewElement.fetchPopupFeatures(event.detail.screenPoint, {
            pointerType: event.detail.pointerType,
          });




          // Iterate through the returned graphics once the generator resolves.
          const graphics = await Array.fromAsync(generator);
          if (graphics.length === 0) {
            return;
          }


          const blocksByHeading = new Map(layerBlockArray.map((block) => [block.heading, block]));
          graphics.forEach((graphic) => {
            const block = blocksByHeading.get(graphic.layer.title);
            if (!block) {
              return;
            }


            // Show/attach only the blocks that have results for this click.
            if (block.hidden) {
              block.hidden = false;
              panel.appendChild(block);
            }


            const featureChild = document.createElement("arcgis-feature");
            featureChild.graphic = graphic;
            block.appendChild(featureChild);


            // If the graphic comes from a feature layer, add a highlight
            // to that feature using the layerView.highlight method.
            if (graphic.layer.type === "feature") {
              layerViews.forEach((layerView) => {
                if (graphic.layer.name === layerView.layer.name) {
                  highlightHandles.add(layerView.highlight(graphic));
                }
              });
            }
          });


        },
      );
    </script>
  </body>
</html>
```

