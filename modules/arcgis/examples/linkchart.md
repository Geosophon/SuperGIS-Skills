# Create a LinkChart

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/linkchart/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Create a LinkChart | Sample | ArcGIS Maps SDK for JavaScript</title>


    <link rel="stylesheet" href="https://js.arcgis.com/5.1/esri/themes/light/main.css" />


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
    <script type="module">
      const [WebLinkChart, LinkChartView, KnowledgeGraphService, LinkChartLayer, PopupTemplate, Legend, LayerList] =
        await $arcgis.import([
          "@arcgis/core/WebLinkChart.js",
          "@arcgis/core/views/LinkChartView.js",
          "@arcgis/core/rest/knowledgeGraphService.js",
          "@arcgis/core/layers/LinkChartLayer.js",
          "@arcgis/core/PopupTemplate.js",
          "@arcgis/core/widgets/Legend.js",
          "@arcgis/core/widgets/LayerList.js",
        ]);


      /**
       * Credentials to sign in to the knowledge graph service:
       * username: viewer01
       * password: I68VGU^nMurF
       */
      //url to knowledge graph service
      const url = "https://sampleserver7.arcgisonline.com/server/rest/services/Hosted/BumbleBees/KnowledgeGraphServer";
      //initialize link chart canvas and link chart view
      const linkChart = new WebLinkChart({});


      const view = new LinkChartView({
        container: "viewDiv",
        map: linkChart,
      });
      view.ui.add(new Legend({ view: view }), "bottom-left");
      view.ui.add(new LayerList({ view: view }), "top-right");


      const initializeLayer = async () => {
        // fetch the knowledge graph
        const knowledgeGraph = await KnowledgeGraphService.fetchKnowledgeGraph(url);
        //query the knowledge graph to get only the research grade observations and the users who made and reviewed those observations


        const results = await KnowledgeGraphService.executeQuery(knowledgeGraph, {
          openCypherQuery: `MATCH path=(o:Observation{quality_grade: "research"})-[r:Observed|Reviewed]-(u:User) RETURN path`,
        });
        //create a js map object of the ids and entity and relationship types from the records returned
        //from the query to include in the layer.
        let members = new Map();
        let memberslist = new Map();
        for (const result of results.resultRows) {
          for (const index in result[0].path) {
            const record = result[0].path[index];
            if (!memberslist.has(record.typeName)) {
              memberslist.set(record.typeName, { useAllData: false, members: new Map() });
            }
            memberslist.get(record.typeName).members.set(record.id, { id: record.id });
          }
        }


        //only create a sublayer for the specified named types.
        const inclusionDef = {
          generateAllSublayers: false,
          namedTypeDefinitions: memberslist,
        };


        //create the layer
        //the initializationInclusionModeDefinition is an optional constructor property. If excluded, all records in the graph will be included and
        //an inclusionModeDefinition defined from all records in the graph at the time of layer creation.
        const lcLayer = new LinkChartLayer({
          url: url,
          initializationInclusionModeDefinition: inclusionDef, //optional
        });
        //Once the layer has loaded, you can enable popups or change the configuration of a specific sublayer.
        //This is optional
        await lcLayer.load();
        lcLayer.layers.forEach((sublayer) => {
          sublayer.popupTemplate = sublayer.createPopupTemplate();
        });
        //add layer to link chart
        linkChart.add(lcLayer);
        //zoom to link chart extent
        view.when(async () => {
          await view.goTo(view.map.diagramNodesExtent);
        });
      };
      initializeLayer();
    </script>
  </head>


  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```

