# Intro to OrientedImageryLayer

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/layers-orientedimagerylayer/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Intro to OrientedImageryLayer | Sample | ArcGIS Maps SDK for JavaScript</title>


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


      <arcgis-oriented-imagery-viewer slot="top-right"></arcgis-oriented-imagery-viewer>


    </arcgis-map>


    <script type="module">
      const [Map, OrientedImageryLayer] = await $arcgis.import([
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/OrientedImageryLayer.js",
      ]);


      const viewElement = document.querySelector("arcgis-map");
      const orientedImageryViewer = document.querySelector("arcgis-oriented-imagery-viewer");




      // Create an instance of OrientedImageryLayer based on a portal item.
      const layer = new OrientedImageryLayer({
        portalItem: { id: "ca2aa99099414ff7aba2f1e3721f4218" },
      });


      // Create a map instance and set the basemap and layer in its constructor.
      const map = new Map({ basemap: "hybrid", layers: [layer] });
      viewElement.map = map;


      // Zoom to the full extent of the layer when it loads.
      await viewElement.whenLayerView(layer);
      viewElement.goTo(layer.fullExtent, { animate: true, duration: 2500 });
      // Configure the oriented imagery viewer component with its corresponding layer.
      orientedImageryViewer.layer = layer;


    </script>
  </body>
</html>
```

