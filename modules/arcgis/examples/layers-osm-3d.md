# OpenStreetMapLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-osm-3d/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>OpenStreetMapLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript -->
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
    <arcgis-scene ground="world-elevation">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-navigation-toggle slot="top-left"></arcgis-navigation-toggle>
      <arcgis-compass slot="top-left"></arcgis-compass>
    </arcgis-scene>


    <script type="module">
      const OpenStreetMapLayer = await $arcgis.import("@arcgis/core/layers/OpenStreetMapLayer.js");


      // Get the reference to the Scene component
      const viewElement = document.querySelector("arcgis-scene");
      await viewElement.viewOnReady();


      // create and add OpenStreetMap layer
      const osmLayer = new OpenStreetMapLayer();
      viewElement.map.add(osmLayer);
    </script>
  </body>
</html>
```

