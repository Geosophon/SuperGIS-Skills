# Working with KnowledgeGraphLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/knowledgegraph-knowledgegraphlayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Working with KnowledgeGraphLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <arcgis-map basemap="topo">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-layer-list slot="top-right"></arcgis-layer-list>
      <arcgis-legend slot="bottom-left"></arcgis-legend>
    </arcgis-map>


    <script type="module">
      const [knowledgeGraphService, KnowledgeGraphLayer] = await $arcgis.import([
        "@arcgis/core/rest/knowledgeGraphService.js",
        "@arcgis/core/layers/KnowledgeGraphLayer.js",
      ]);


      /**
       * Credentials to sign in to the knowledge graph service:
       * username: viewer01
       * password: I68VGU^nMurF
       */




      // set knowledge graph with url to service
      const url = "https://sampleserver7.arcgisonline.com/server/rest/services/Hosted/BumbleBees/KnowledgeGraphServer";
      const knowledgeGraph = await knowledgeGraphService.fetchKnowledgeGraph(url);


      const viewElement = document.querySelector("arcgis-map");
      await viewElement.viewOnReady();


      //query the knowledge graph to get only the research grade observations
      const results = await knowledgeGraphService.executeQuery(knowledgeGraph, {
        openCypherQuery: `MATCH (o:Observation{quality_grade: "research"}) RETURN o`,
      });


      //create a js map object of the ids and named types from the records returned from the query to include in the layer.
      let memberslist = new Map();
      for (const result of results.resultRows) {
        for (const index in result) {
          const record = result[index];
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
      //the inclusionModeDefinition is an optional property for layer construction. If not defined, all records in the graph will be included and the knowledge graph
      // layer will be dynamic.
      //Any non spatial entity types and all relationship types will be included as table sublayers and will not be drawn on the map
      const kgLayer = new KnowledgeGraphLayer({
        url: url,
        inclusionModeDefinition: inclusionDef, //optional
      });


      //Once the layer has loaded, you can enable popups or change the configuration of a specific sublayer.
      //This is optional
      await kgLayer.load();




      kgLayer.layers.forEach((sublayer) => {
        sublayer.popupTemplate = sublayer.createPopupTemplate();
      });
      //add layer to map component
      viewElement.map.add(kgLayer);


    </script>
  </body>
</html>
```

