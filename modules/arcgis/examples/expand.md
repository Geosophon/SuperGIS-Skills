# Expand component

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/expand/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Expand component | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        margin: 0;
        height: 100%;
      }
    </style>
  </head>


  <body>
    <arcgis-scene basemap="satellite">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand expanded slot="top-right">
        <arcgis-basemap-gallery></arcgis-basemap-gallery>
      </arcgis-expand>
    </arcgis-scene>


    <script type="module">
      const reactiveUtils = await $arcgis.import("@arcgis/core/core/reactiveUtils.js");


      const basemapGallery = document.querySelector("arcgis-basemap-gallery");
      const expand = document.querySelector("arcgis-expand");
      const viewElement = document.querySelector("arcgis-scene");


      await viewElement.viewOnReady();
      // close the expand whenever a basemap is selected
      // on mobile devices
      reactiveUtils.watch(
        () => basemapGallery.activeBasemap,
        () => {
          const mobileSize = viewElement.offsetWidth < 500 || viewElement.offsetHeight < 500;
          if (mobileSize) {
            expand.collapse();
          }
        },
      );
    </script>
  </body>
</html>
```

