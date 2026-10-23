# WebTileLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-webtile-3d/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>WebTileLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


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
  </head>
  <body>
    <arcgis-scene ground="world-elevation" scale="50000000" center="-65, -17">
      <arcgis-home slot="top-left"></arcgis-home>
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-navigation-toggle slot="top-left"></arcgis-navigation-toggle>
      <arcgis-compass slot="top-left"></arcgis-compass>
    </arcgis-scene>
    <script type="module">
      const [WebTileLayer] = await $arcgis.import(["@arcgis/core/layers/WebTileLayer.js"]);


      const viewElement = document.querySelector("arcgis-scene");


      await viewElement.viewOnReady();
      const tiledLayer = new WebTileLayer({
        urlTemplate: "https://{subDomain}.tile.openstreetmap.org/{z}/{x}/{y}.png",
        subDomains: ["a", "b", "c"],
        copyright:
          'Map data from &#x26;copy; <a href="https://www.openstreetmap.org/copyright" target="_blank">OpenStreetMap</a> contributors',
      });
      viewElement.map.add(tiledLayer);
    </script>
  </body>
</html>
```

