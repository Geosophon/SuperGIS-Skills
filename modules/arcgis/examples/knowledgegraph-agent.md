# AI Assistant Knowledge Agent (beta)

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/knowledgegraph-agent/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>AI Assistant Knowledge Agent (beta) | Sample | ArcGIS Maps SDK for JavaScript</title>
    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>
  </head>


  <body>
    <calcite-shell>
      <arcgis-link-chart id="item-graph">
        <arcgis-zoom slot="top-left"></arcgis-zoom>
        <arcgis-expand slot="top-left">
          <arcgis-legend></arcgis-legend>
        </arcgis-expand>
      </arcgis-link-chart>
      <calcite-shell-panel slot="panel-end" width="l" id="assistant-panel">
        <calcite-panel>
          <arcgis-assistant
            log-enabled
            copy-enabled
            heading="Portal item dependency graph"
            description="Explore how portal items in an organization are connected."
            entry-message="Hello! I'm here to help you explore your knowledge graph data."
          >
            <arcgis-assistant-knowledge-agent reference-element="#item-graph"></arcgis-assistant-knowledge-agent>
          </arcgis-assistant>
        </calcite-panel>
      </calcite-shell-panel>
    </calcite-shell>


    <script type="module">
      const [WebLinkChart] = await $arcgis.import(["@arcgis/core/WebLinkChart.js"]);
      const assistantElement = document.querySelector("arcgis-assistant");
      assistantElement.suggestedPrompts = [
        "Expand the link chart to show all maps that depend on this feature service",
        "What item has the most dependencies?",
        "Apply tree layout to the link chart",
      ];


      //load the link chart from an entry portal item and set it to the view
      //this is required when the link chart is on a different portal than the AI assistant.
      const viewElement = document.querySelector("arcgis-link-chart");
      const lc = new WebLinkChart({
        portalItem: {
          id: "5ea1988a456a4e7f8f48eee4e683985e",
          portal: {
            url: "https://sampleserver7.arcgisonline.com/portal",
          },
        },
      });


      await lc.load();
      viewElement.map = lc;
    </script>
  </body>
</html>
```

