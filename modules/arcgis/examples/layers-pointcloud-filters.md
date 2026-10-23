# Filter points in a PointCloudLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-pointcloud-filters/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Filter points in a PointCloudLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      calcite-panel {
        width: 380px;
      }


      calcite-radio-button-group {
        margin-left: 10px;
        margin-top: 10px;
      }


      .filter-help {
        margin-top: 0px;
        margin-left: 10px;
        color: var(--calcite-color-text-2);
        font-size: var(--calcite-font-size--1);
        line-height: 1.3;
      }
    </style>
  </head>


  <body>
    <arcgis-scene item-id="70f32836cb904938aec89050d1611724">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-navigation-toggle slot="top-left"></arcgis-navigation-toggle>
      <arcgis-compass slot="top-left"></arcgis-compass>


      <calcite-panel slot="bottom-left" heading="Point cloud filtering">
        <calcite-radio-button-group id="filterGroup" name="pclFilter" layout="vertical">
          <calcite-label layout="inline">
            <calcite-radio-button value="noFilter" checked></calcite-radio-button>No filter
          </calcite-label>
          <calcite-label layout="inline">
            <calcite-radio-button value="vegetation"></calcite-radio-button>Filter vegetation points from the first
            return
          </calcite-label>
          <calcite-label layout="inline">
            <calcite-radio-button value="buildings"></calcite-radio-button>Filter building points
          </calcite-label>
        </calcite-radio-button-group>


        <div class="filter-help">
          <p>Filters are applied to the point cloud based on LAS classification (CLASS_CODE) and return values.</p>
        </div>
      </calcite-panel>
    </arcgis-scene>


    <script type="module">
      /******************************************************************
       *
       * Find the PointCloudLayer within the Scene. Once loaded, apply
       * filters based on point categories and return values.
       *
       ******************************************************************/
      const viewElement = document.querySelector("arcgis-scene");
      await viewElement.viewOnReady();


      // Find the point cloud layer in the scene's map
      const pcLayer = viewElement.map.allLayers.find((layer) => layer.type === "point-cloud");
      if (!pcLayer) {
        throw new Error("PointCloudLayer not found in the WebScene.");
      }


      const vegetationFilter = [
        // show only points that represent vegetation
        {
          type: "value",
          field: "CLASS_CODE",
          mode: "include",
          // values includes high vegetation
          values: [5],
        },
        // show only points from the first return
        // (highest points in the landscape)
        {
          type: "return",
          field: "RETURNS",
          includedReturns: ["firstOfMany", "single"],
        },
      ];


      const buildingsFilter = [
        {
          type: "value",
          field: "CLASS_CODE",
          mode: "include",
          // only the building value is passed
          values: [6],
        },
      ];


      function applyFilter(value) {
        switch (value) {
          case "vegetation":
            pcLayer.filters = vegetationFilter;
            break;
          case "buildings":
            pcLayer.filters = buildingsFilter;
            break;
          default:
            pcLayer.filters = [];
        }
      }


      const filterGroup = document.getElementById("filterGroup");
      // Calcite RadioButtonGroup emits a custom event
      filterGroup.addEventListener("calciteRadioButtonGroupChange", (event) => {
        const value = event?.target?.selectedItem.value;
        applyFilter(value);
      });


      // Ensure initial state applies (No filter)
      applyFilter(filterGroup.value);
    </script>
  </body>
</html>
```

