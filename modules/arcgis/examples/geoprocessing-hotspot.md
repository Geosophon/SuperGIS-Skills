# Geoprocessing - hotspot analysis

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/geoprocessing-hotspot/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Geoprocessing - hotspot analysis | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      .label {
        color: white;
      }


      .wrapper {
        display: flex;
        width: 100%;
      }


      .container {
        justify-content: center;
      }


      #dates-container {
        justify-content: space-evenly;
      }


      #button-container {
        margin: 20px 0;
      }


      arcgis-legend {
        margin-top: 20px;
      }


      calcite-button {
        --calcite-button-background-color: rgba(229, 89, 52, 0.75);
        --calcite-button-text-color: white;
      }
    </style>
  </head>


  <body class="calcite-mode-dark">
    <calcite-shell>
      <arcgis-map id="map" basemap="dark-gray-vector" center="-122.812, 45.474" zoom="12">
        <arcgis-zoom slot="top-left"></arcgis-zoom>
      </arcgis-map>
      <calcite-shell-panel slot="panel-end" width="m">
        <calcite-panel>
          <div slot="content-top" class="wrapper" id="dates-container">
            <div class="label">From: <b>01/01/1998</b></div>
            <div class="label">To: <b>05/31/1998</b></div>
          </div>
          <div class="wrapper container" id="button-container">
            <calcite-button id="hotspot-button" icon-start="analysis" scale="l" width="auto"
              >Analyze 911 Calls</calcite-button
            >
          </div>
          <div class="wrapper container">
            <div class="label"><status id="message"></status></div>
          </div>
          <arcgis-legend id="result-legend" reference-element="map" hidden></arcgis-legend>
        </calcite-panel>
      </calcite-shell-panel>
    </calcite-shell>


    <script type="module">
      const geoprocessor = await $arcgis.import("@arcgis/core/rest/geoprocessor.js");


      const viewElement = document.querySelector("arcgis-map");
      const hotspotButton = document.getElementById("hotspot-button");
      const legend = document.getElementById("result-legend");


      await viewElement.componentOnReady();


      hotspotButton.addEventListener("click", findHotspot);


      const message = document.getElementById("message");


      // create geoprocessor URL
      const gpUrl =
        "https://sampleserver6.arcgisonline.com/arcgis/rest/services/911CallsHotspot/GPServer/911%20Calls%20Hotspot";


      async function findHotspot() {
        const params = {
          Query: buildDefinitionQuery(),
        };


        // clean up previous results
        cleanup();


        try {
          const jobInfo = await geoprocessor.submitJob(gpUrl, params);
          // geoprocessor submitJob, returns a JobInfo object
          const options = {
            statusCallback: (jobInfo1) => {
              progTest(jobInfo1);
            },
          };
          // once the job completes, add resulting layer to map
          jobInfo.waitForJobCompletion(options).then((jobInfo2) => {
            drawResultData(jobInfo2);
          });
        } catch (error) {
          message.innerText = `Failed to successfully submitJob:\n
            ${error}`;
        }
      }


      function buildDefinitionQuery() {
        let defQuery;
        // get dates and build definition expression


        const startDate = "1998-01-01 00:00:00";
        const endDate = "1998-05-31 00:00:00";
        const def = [];
        def.push(`(Date >= date '${startDate}' and Date <= date '${endDate}')`);


        if (def.length > 1) {
          defQuery = def.join(" AND ");
        }
        return defQuery;
      }


      function cleanup() {
        legend.hidden = true;
        // remove the geoprocessing result layer from the map
        viewElement.map.layers.forEach((layer, i) => {
          if (layer.title === "HotspotLayer") {
            viewElement.map.remove(layer);
          }
        });
      }


      async function drawResultData(result) {
        // add wait message
        message.textContent = "Adding MapImageLayer to the map...";


        // use the result (JobInfo object) to fetch a MapImageLayer
        try {
          const resultLayer = await result.fetchResultMapImageLayer(result.jobId);
          resultLayer.opacity = 0.7;
          resultLayer.title = "HotspotLayer";


          // add the result layer to the map
          viewElement.map.add(resultLayer);


          // once the MapImageLayer is added to the map,
          // update the message and add the legend
          resultLayer.on("layerview-create", () => {
            message.textContent = `Job status: "job-succeeded"`;
            // show the legend for the geoprocessing service result
            legend.hidden = false;
          });


          // if an error is produced when adding the MapImageLayer to the map,
          // update the message
          resultLayer.on("layerview-create-error", (event) => {
            legend.hidden = true;
            message.innerText = `Failed to add the MapImageLayer geoprocessing service output:\n
                ${event.error.message}\n ${event.error.details.url}`;
          });
        } catch (error) {
          legend.hidden = true;
          // if an error is produced when fetching the MapImageLayer from the geoprocessing service
          // display an error.
          message.innerText = `Failed to add the MapImageLayer geoprocessing service output:\n
            ${error}`;
        }
      }




      function progTest(value) {
        message.textContent = `Job status: "${value.jobStatus}"`;
      }


      function errBack(error) {
        message.textContent = "";
      }
    </script>
  </body>
</html>
```

