# ElevationProfile Widget

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/widgets-elevation-profile/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>ElevationProfile Widget | Sample | ArcGIS Maps SDK for JavaScript</title>


    <style>
      html,
      body,
      #viewDiv {
        height: 100%;
        margin: 0;
      }


      .esri-elevation-profile.esri-component.esri-widget--panel {
        width: 350px !important;
      }
    </style>


    <link rel="stylesheet" href="https://js.arcgis.com/5.1/esri/themes/light/main.css" />
    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <script type="module">
      const [WebScene, SceneView, ElevationProfile] = await $arcgis.import([
        "@arcgis/core/WebScene.js",
        "@arcgis/core/views/SceneView.js",
        "@arcgis/core/widgets/ElevationProfile.js",
      ]);


      const webscene = new WebScene({
        portalItem: {
          id: "9a542f6755274436985617a462ffdf44",
        },
      });


      // create the scene view
      const view = new SceneView({
        container: "viewDiv",
        map: webscene,
        camera: {
          position: {
            spatialReference: { latestWkid: 3857, wkid: 102100 },
            x: -8238359,
            y: 4967229,
            z: 686,
          },
          heading: 353,
          tilt: 66,
        },
      });


      // create the elevation profile widget
      const elevationProfile = new ElevationProfile({
        view: view,
        // configure widget with desired profile lines
        profiles: [
          {
            type: "ground", // first profile line samples the ground elevation
          },
          {
            type: "view", // second profile samples the view and shows building profiles
          },
        ],
        // hide the select button
        // this button can be displayed when there are polylines in the
        // scene to select and display the elevation profile for
        visibleElements: {
          selectButton: false,
        },
      });


      // add the widget to the view
      view.ui.add(elevationProfile, "top-right");
    </script>
  </head>


  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```

