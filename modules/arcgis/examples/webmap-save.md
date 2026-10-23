# Save a web map

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/webmap-save/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Save a web map | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <arcgis-map>
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand slot="top-left" group="top-left">
        <arcgis-legend></arcgis-legend>
      </arcgis-expand>
      <arcgis-expand slot="top-left" group="top-left">
        <arcgis-layer-list></arcgis-layer-list>
      </arcgis-expand>
      <arcgis-expand slot="top-left" group="top-left">
        <arcgis-basemap-gallery></arcgis-basemap-gallery>
      </arcgis-expand>
      <calcite-panel slot="top-right">
        <calcite-block expanded heading="Save WebMap">
          <calcite-label>
            Webmap title
            <calcite-input id="webMapTitle" type="text" value="My WebMap"></calcite-input>
          </calcite-label>
          <calcite-button id="saveWebMap" width="full" disabled>Save</calcite-button>
        </calcite-block>
      </calcite-panel>
    </arcgis-map>
    <calcite-dialog id="overlayDiv" heading="Save WebMap" modal scale="s" width="s">
      <label id="info"></label>
      <calcite-button id="OK" slot="footer-end">OK</calcite-button>
    </calcite-dialog>


    <script type="module">
      const [WebMap] = await $arcgis.import(["@arcgis/core/WebMap.js"]);


      let webmapId = "06ca49d0ddb447e7817cfc343ca30df9";
      if (window.location.href.indexOf("?id=") > 0) {
        webmapId = window.location.href.split("?id=")[1];
      }
      const viewElement = document.querySelector("arcgis-map");


      /************************************************************
       * Creates a new webmap instance. A WebMap can reference
       * a PortalItem ID that represents a WebMap saved to
       * arcgis.com or an on-premise portal.
       ************************************************************/
      const map = new WebMap({
        portalItem: {
          id: webmapId,
        },
      });


      viewElement.map = map;
      await viewElement.viewOnReady();
      // When the webmap and view resolve, display the webmap's
      // new title in the Div
      const title = document.getElementById("webMapTitle");
      const save = document.getElementById("saveWebMap");
      save.disabled = false;
      save.addEventListener("click", () => {
        // item automatically casts to a PortalItem instance by saveAs
        const item = {
          title: title.value,
        };


        // Update properties of the WebMap related to the view.
        // This should be called just before saving a webmap.
        map.updateFrom(viewElement.view).then(() => {
          map
            .saveAs(item)
            .then((item) => {
              // link to the newly-created web map item
              const itemPageUrl = `${item.portal.url}/home/item.html?id=${item.id}`;
              const link = `<a target="_blank" href="${itemPageUrl}">${title.value}</a>`;


              statusMessage(`<br> Successfully saved as <i>${link}</i>`);
            })
            // Save didn't work correctly
            .catch((error) => {
              if (error.name != "identity-manager:user-aborted") {
                statusMessage(`<br> Error ${error}`);
              }
            });
        });
      });


      const overlay = document.getElementById("overlayDiv");
      const ok = document.getElementById("OK");


      function statusMessage(info) {
        document.getElementById("info").innerHTML = info;
        overlay.open = true;
      }


      ok.addEventListener("click", () => {
        overlay.open = false;
      });
    </script>
  </body>
</html>
```

