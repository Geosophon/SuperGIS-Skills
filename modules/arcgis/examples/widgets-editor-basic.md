# Edit features with the Editor widget

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/widgets-editor-basic/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Edit features with the Editor widget | Sample | ArcGIS Maps SDK for JavaScript</title>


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
      const [WebMap, MapView, Editor] = await $arcgis.import([
        "@arcgis/core/WebMap.js",
        "@arcgis/core/views/MapView.js",
        "@arcgis/core/widgets/Editor.js",
      ]);


      // Create a map from the referenced webmap item id
      const webmap = new WebMap({
        portalItem: {
          id: "4793230052ed498ebf1c7bed9966bd35",
        },
      });


      const view = new MapView({
        container: "viewDiv",
        map: webmap,
      });


      view.when(() => {
        const editor = new Editor({
          view: view,
          formSystem: "next",
        });


        // Add the widget to the view
        view.ui.add(editor, "top-right");
      });
    </script>
  </head>


  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```

