# Highlight areas intersecting borough boundaries

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/featureeffect-multiple-effects/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Highlight areas intersecting borough boundaries | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>
    <style>
      html,
      body {
        height: 100%;
        margin: 0;
      }


      #titleDiv {
        background: #ffffff;
        padding: 5px;
        font-size: 1.1rem;
      }
    </style>
  </head>


  <body>
    <arcgis-map item-id="9e82b12a5e8d4337ae8a683a4274fb02">
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-expand slot="top-left" expand-icon="legend" expand-tooltip="Expand Legend">
        <arcgis-legend></arcgis-legend>
      </arcgis-expand>
      <div id="titleDiv" slot="top-right">
        Index of multiple deprivation along the borough boundaries of Greater London
      </div>
    </arcgis-map>


    <script type="module">
      const viewElement = document.querySelector("arcgis-map");
      await viewElement.viewOnReady();


      // find the layer that shows IMD 2019 deciles in
      // Lower layer Super Output Areas of greater London
      const imdLayer = viewElement.map.layers.items[0];
      // filter Lower layer Super Output Areas that intersect
      // boundaries of boroughs in greater London
      const featureFilter = {
        where: "BoroughEdge='true'",
      };
      imdLayer.featureEffect = {
        filter: featureFilter,
        includedEffect: "drop-shadow(3px, 3px, 3px, black)",
        excludedEffect: "blur(1px) brightness(65%)",
      };
    </script>
  </body>
</html>
```

