# Composite blending

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/blendmode-grouplayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Composite blending | Sample | ArcGIS Maps SDK for JavaScript</title>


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
    <!-- Note: popup-component-enabled enables the Popup component (beta). See https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-map/#popupComponentEnabled for details. -->
    <arcgis-map popup-component-enabled>
      <arcgis-zoom slot="top-left"></arcgis-zoom>
    </arcgis-map>


    <script type="module">
      const [Map, GroupLayer, FeatureLayer, ImageryLayer, VectorTileLayer] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/GroupLayer.js",
        "@arcgis/core/layers/FeatureLayer.js",
        "@arcgis/core/layers/ImageryLayer.js",
        "@arcgis/core/layers/VectorTileLayer.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");


      const map = new Map({
        basemap: {
          baseLayers: [
            new VectorTileLayer({
              portalItem: {
                id: "f5ada26f334745c097fc801c911ebbd6",
              },
            }),
            new FeatureLayer({
              portalItem: {
                id: "b36ffa14d4e243f2b6887868eba80642",
              },
            }),
          ],
        },
      });


      viewElement.map = map;
      viewElement.extent = {
        spatialReference: {
          latestWkid: 102003,
          wkid: 102003,
        },
        xmax: 1874643.2331984383,
        xmin: -2268085.08383833,
        ymax: 1306570.485845424,
        ymin: -962852.3969934431,
      };
      viewElement.minScale = 30999535;
      viewElement.constraints.snapToZoom = false;


      const featureLayer = new FeatureLayer({
        portalItem: { id: "c786669a00b547c995f0cc970dc007d8" },
        opacity: 1,
      });


      const imageryLayer = new ImageryLayer({
        blendMode: "destination-in",
        url: "https://sampleserver6.arcgisonline.com/arcgis/rest/services/NLCDLandCover2001/ImageServer",
        renderer: {
          type: "unique-value",
          field: "Value",
          uniqueValueInfos: [
            {
              value: 82,
              label: "Cultivated crops",
              symbol: { type: "simple-fill", color: "black" },
            },
          ],
        },
      });




      const groupLayer = new GroupLayer({
        layers: [featureLayer, imageryLayer],
      });


      viewElement.map.add(groupLayer);


    </script>
  </body>
</html>
```

