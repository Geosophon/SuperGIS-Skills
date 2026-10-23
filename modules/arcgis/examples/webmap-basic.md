# Load a basic WebMap

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/webmap-basic/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Load a basic WebMap | Sample | ArcGIS Maps SDK for JavaScript</title>


    <style>
      html,
      body,
      #viewDiv {
        height: 100%;
        margin: 0;
      }
    </style>


    <link rel="stylesheet" href="https://js.arcgis.com/5.1/esri/themes/light/main.css" />


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <script type="module">
      const [MapView, WebMap] = await $arcgis.import(["@arcgis/core/views/MapView.js", "@arcgis/core/WebMap.js"]);


      /************************************************************
       * Creates a new WebMap instance. A WebMap must reference
       * a PortalItem ID that represents a WebMap saved to
       * arcgis.com or an on-premise portal.
       *
       * To load a WebMap from an on-premise portal, set the portal
       * url with config.portalUrl.
       ************************************************************/
      const webmap = new WebMap({
        portalItem: {
          // autocasts as new PortalItem()
          id: "f2e9b762544945f390ca4ac3671cfa72",
        },
      });


      /************************************************************
       * Set the WebMap instance to the map property in a MapView.
       ************************************************************/
      const view = new MapView({
        map: webmap,
        container: "viewDiv",
      });
    </script>
  </head>


  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```

