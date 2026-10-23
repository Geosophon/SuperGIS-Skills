# FeatureTable widget

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/widgets-featuretable/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>FeatureTable widget | Sample | ArcGIS Maps SDK for JavaScript</title>


    <link rel="stylesheet" href="https://js.arcgis.com/5.1/esri/themes/light/main.css" />
    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
      .container {
        height: 100%;
        width: 100%;
      }
    </style>
    <script type="module">
      const [FeatureLayer, FeatureTable] = await $arcgis.import([
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/widgets/FeatureTable.js",
      ]);


      const featureLayer = new FeatureLayer({
        url: "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/CollegesUniversities/FeatureServer/0",
        title: "US Colleges and Universities",
      });


      // Create the FeatureTable from the provided FeatureLayer
      const featureTable = new FeatureTable({
        layer: featureLayer,
        multiSortEnabled: true,
        visibleElements: { selectionColumn: false },
        tableTemplate: {
          // autocastable to TableTemplate
          // The table template's columnTemplates are used to determine which attributes are shown in the table
          columnTemplates: [
            // Array of either FieldColumnTemplates or GroupColumnTemplates
            {
              // autocastable to FieldColumnTemplate
              type: "field",
              fieldName: "FID",
              label: "ID",
              // This field will not be shown in the table
              visible: false,
            },
            {
              type: "field",
              fieldName: "NAME",
              label: "School Name",
              // The table will be sorted by this column
              // in ascending order
              direction: "asc", // This is required for initial sorting
              initialSortPriority: 1, // This columns get priority after Enrollment
            },
            {
              type: "field",
              fieldName: "TOT_ENROLL",
              label: "Enrollment",
              direction: "asc", // This is required for initial sorting
              initialSortPriority: 0, // This column gets the highest sort priority
            },
            {
              type: "field",
              fieldName: "WEBSITE",
              label: "Website",
            },
            {
              type: "field",
              fieldName: "ADDRESS",
              label: "Address",
              visible: false,
            },
            {
              type: "field",
              fieldName: "CITY",
              label: "City",
            },
            {
              type: "field",
              fieldName: "STATE",
              label: "State",
            },
            {
              type: "field",
              fieldName: "ZIP",
              label: "Zip Code",
            },
            {
              type: "field",
              fieldName: "TELEPHONE",
              label: "Phone Number",
            },
          ],
        },
        container: document.getElementById("tableDiv"),
      });
    </script>
  </head>
  <body>
    <div class="container">
      <div id="tableDiv"></div>
    </div>
  </body>
</html>
```

