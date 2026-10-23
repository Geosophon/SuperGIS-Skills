# Swap web maps in the same view

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/webmap-swap/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Swap web maps in the same view | Sample | ArcGIS Maps SDK for JavaScript</title>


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
      <calcite-segmented-control slot="header" scale="l" width="full">
        <calcite-segmented-control-item value="0" checked> Missing Migrants </calcite-segmented-control-item>
        <calcite-segmented-control-item value="1"> Refugee Routes </calcite-segmented-control-item>
        <calcite-segmented-control-item value="2"> 2015 European Sea Arrivals </calcite-segmented-control-item>
      </calcite-segmented-control>


      <arcgis-map>
        <arcgis-zoom slot="top-left"></arcgis-zoom>
      </arcgis-map>
    </calcite-shell>


    <script type="module">
      const [Map, WebMap] = await $arcgis.import(["@arcgis/core/Map.js", "@arcgis/core/WebMap.js"]);


      const viewElement = document.querySelector("arcgis-map");
      const segmentedControl = document.querySelector("calcite-segmented-control");


      const webmapids = [
        "ad5759bf407c4554b748356ebe1886e5",
        "71ba2a96c368452bb73d54eadbd59faa",
        "45ded9b3e0e145139cc433b503a8f5ab",
      ];




      // Create multiple WebMap instances.
      const webmaps = webmapids.map((webmapid) => {
        return new WebMap({
          portalItem: { id: webmapid }, // autocasts as new PortalItem()
        });
      });




      viewElement.map = webmaps[0];




      segmentedControl.addEventListener("calciteSegmentedControlChange", ({ target }) => {
        viewElement.map = webmaps[target.value];
      });


    </script>
  </body>
</html>
```

