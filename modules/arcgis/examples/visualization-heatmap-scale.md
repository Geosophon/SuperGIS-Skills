# Create a scale-dependent visualization

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/visualization-heatmap-scale/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Create a scale-dependent visualization | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }
      #note {
        padding: 10px;
        width: 300px;
        font-size: var(--calcite-font-size);
      }
    </style>
  </head>


  <body>
    <arcgis-map item-id="559f46c1162d4a09901438d92148e53a">
      <arcgis-popup slot="popup"></arcgis-popup>
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand slot="top-left" expand-icon="question" expand-tooltip="How to use this sample" expanded>
        <div id="note">As you zoom in, the style will switch from a heatmap to individual points.</div>
      </arcgis-expand>
      <arcgis-legend slot="bottom-left"></arcgis-legend>
    </arcgis-map>
    <script type="module">
      const reactiveUtils = await $arcgis.import("@arcgis/core/core/reactiveUtils.js");


      const viewElement = document.querySelector("arcgis-map");
      await viewElement.viewOnReady();
      viewElement.constraints.minScale = 1155582;


      const layer = viewElement.map.layers.getItemAt(0);
      const heatmapRenderer = layer.renderer.clone();


      // This simple renderer render all points as simple markers
      const simpleRenderer = {
        type: "simple",
        symbol: {
          type: "simple-marker",
          color: "#c80000",
          size: 5,
        },
      };


      // When the scale is larger than 1:72,224 (zoomed in past that scale),
      // then switch from a heatmap renderer to a simple renderer. When zoomed
      // out beyond that scale, switch back to the heatmap renderer
      reactiveUtils.watch(
        () => viewElement.scale,
        (scale) => {
          layer.renderer = scale <= 72224 ? simpleRenderer : heatmapRenderer;
        },
      );


      // Hide the instructions when the user starts interacting with the sample
      const expandElement = document.querySelector("arcgis-expand");
      reactiveUtils
        .whenOnce(() => viewElement.interacting)
        .then(() => {
          expandElement.expanded = false;
        });
    </script>
  </body>
</html>
```

