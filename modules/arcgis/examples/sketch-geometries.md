# Sketch widget

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/sketch-geometries/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Sketch widget | Sample | ArcGIS Maps SDK for JavaScript</title>


    <link rel="stylesheet" href="https://js.arcgis.com/5.1/esri/themes/light/main.css" />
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
    <script type="module">
      const [Sketch, Map, GraphicsLayer, MapView] = await $arcgis.import([
        "@arcgis/core/widgets/Sketch.js",
        "@arcgis/core/Map.js",
        "@arcgis/core/layers/GraphicsLayer.js",
        "@arcgis/core/views/MapView.js",
      ]);


      const graphicsLayer = new GraphicsLayer();


      const map = new Map({
        basemap: "topo-vector",
        layers: [graphicsLayer],
      });


      const view = new MapView({
        container: "viewDiv",
        map: map,
        zoom: 18,
        center: [139.5716, 35.6964],
      });


      view.when(() => {
        const sketch = new Sketch({
          layer: graphicsLayer,
          view: view,
          // graphic will be selected as soon as it is created
          creationMode: "update",
        });


        view.ui.add(sketch, "top-right");
      });
    </script>
  </head>


  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```

