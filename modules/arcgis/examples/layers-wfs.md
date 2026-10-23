# WFSLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-wfs/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>WFSLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body,
      arcgis-map {
        height: 100%;
        margin: 0;
      }


      #panelItem {
        width: 300px;
        height: 75vh;
      }


      #listArea {
        height: 400px;
        overflow: scroll;
      }
    </style>
  </head>


  <body>
    <!-- Note: popup-component-enabled enables the Popup component (beta). See https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#popupComponentEnabled for details. -->
    <arcgis-map center="16.37, 48.20" zoom="10" popup-component-enabled>
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <calcite-panel slot="top-right" id="panelItem" theme="light" scale="s">
        <div style="padding: 12px">
          <calcite-label status="idle" scale="s">
            OGC WFS endpoint
            <calcite-input
              id="endpoint"
              type="text"
              status="idle"
              value="https://data.wien.gv.at/daten/geo"
            ></calcite-input>
          </calcite-label>
          <calcite-button scale="s" slot="input-action" id="getCapabilities"> GetCapabilities </calcite-button>
        </div>
        <calcite-loader id="loader" type="indeterminate" hidden="true"></calcite-loader>
        <calcite-notice id="warning" kind="warning" icon="exclamation-mark-triangle" width="full">
          <div slot="title">Unsupported WFS</div>
          <div slot="message">The WFS service must support WFS 2.0.0 and have GeoJSON output format enabled.</div>
        </calcite-notice>
        <div id="listArea"></div>
      </calcite-panel>
      <arcgis-layer-list slot="bottom-left"></arcgis-layer-list>
    </arcgis-map>
    <script type="module">
      const [Map, WFSLayer, wfsUtils, LayerList] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/WFSLayer.js",
        "@arcgis/core/layers/ogc/wfsUtils.js",
      ]);


      let wfsCapabilities;


      // set up map and view
      const map = new Map({
        basemap: "gray-vector",
      });
      const viewElement = document.querySelector("arcgis-map");
      viewElement.map = map;
      await viewElement.viewOnReady();


      viewElement.popupElement.defaultPopupTemplateEnabled = true; // enable default popup template to display feature attributes


      /**
    // create and add a WFSLayer to the map
    const layer = new WFSLayer({
      url: "https://data.wien.gv.at/daten/geo", // url to your WFS endpoint
      name: "fma:bvme_zhp_vs_culture", // name of the FeatureType
      copyright: "data.gv.at", // copyright text to display in the layer list
    });
    map.add(layer);
    **/


      const wfsEndpoint = document.getElementById("endpoint"); // input value containing WFS endpoint url
      const listArea = document.getElementById("listArea");
      const warning = document.getElementById("warning");
      const loader = document.getElementById("loader"); // create loader icon to display while featuretypes are loading
      const capabilitiesBtn = document.getElementById("getCapabilities");
      capabilitiesBtn.addEventListener("click", getCapabilities);


      function getCapabilities() {
        listArea.textContent = ""; // clear the list of featuretypes when a new GetCapabilites request is execute
        loader.hidden = false;
        const url = wfsEndpoint.value;
        if (url) {
          // call get capabilities request on the WFS endpoint
          wfsUtils
            .getCapabilities(url)
            .then((capabilities) => {
              warning.open = false;
              wfsCapabilities = capabilities;
              // create list of featuretypes from the capabilities result
              createLayerList(wfsCapabilities.featureTypes);
            })
            .catch((error) => {
              warning.open = true;
            });
        }
      }


      // create a list from the featureTypes available in the service
      function createLayerList(featureTypes) {
        const list = document.createElement("calcite-list");
        list.filterEnabled = true;
        featureTypes.forEach((feature) => {
          const listitem = document.createElement("calcite-list-item");
          listitem.label = feature.title;
          listitem.value = feature.name;
          listitem.addEventListener("click", updateSelectedLayer);
          list.appendChild(listitem);
        });
        listArea.appendChild(list);
        loader.hidden = true; // stop loading
      }


      // get information about the selected feature type and add the wfslayer to the map
      function updateSelectedLayer(event) {
        // get the layer name from the clicked item
        const layerName = event.target.value;
        // get layer info for the feature type that was clicked
        wfsUtils.getWFSLayerInfo(wfsCapabilities, layerName).then((wfsLayerInfo) => {
          // remove existing layers from the map
          map.layers.removeAll();
          // create a WFSLayer from the layer info
          const layer = WFSLayer.fromWFSLayerInfo(wfsLayerInfo);
          map.add(layer);
          layer.when(() => {
            // zoom to the layer's extent once it loads
            viewElement.goTo(layer.fullExtent);
          });
        });
      }
    </script>
  </body>
</html>
```

