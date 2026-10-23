# Elevation Profile component

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。

出处：`https://developers.arcgis.com/javascript/latest/sample-code/elevation-profile/`

## html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
    <title>Elevation Profile component | Sample | ArcGIS Maps SDK for JavaScript</title>


    <!-- Load the ArcGIS Maps SDK for JavaScript from CDN -->
    <script type="module" src="https://js.arcgis.com/5.1/"></script>


    <style>
      html,
      body {
        margin: 0;
        height: 100%;
      }


      arcgis-elevation-profile {
        width: 350px;
      }
    </style>
  </head>


  <body>
    <arcgis-scene
      item-id="9a542f6755274436985617a462ffdf44"
      camera-position="-74.006438, 40.6934417, 686"
      camera-tilt="66"
      camera-heading="353"
    >
      <arcgis-zoom slot="top-left"></arcgis-zoom>
      <arcgis-navigation-toggle slot="top-left"></arcgis-navigation-toggle>
      <arcgis-compass slot="top-left"></arcgis-compass>
      <arcgis-elevation-profile slot="top-right"></arcgis-elevation-profile>
    </arcgis-scene>


    <script type="module">
      // Get a reference to the scene and elevation profile components
      const viewElement = document.querySelector("arcgis-scene");
      const arcgisElevationProfile = document.querySelector("arcgis-elevation-profile");


      // Wait for the view to initialize
      await viewElement.viewOnReady();


      // Setup the elevation profiles
      arcgisElevationProfile.profiles = [
        {
          type: "ground", // first profile line samples the ground elevation
        },
        {
          type: "scene", // second profile samples the scene and shows building profiles
        },
      ];
    </script>
  </body>
</html>
```

