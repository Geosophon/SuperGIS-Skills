# 热力图

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/high-density-data/heatmap/`

## 页面

```html
<html>
  <head>

    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>

    <title>
      Fatal car crashes
    </title>

    <style>
      html,
      body,
      #viewDiv {
        padding: 0;
        margin: 0;
        height: 100%;
        width: 100%;
      }
    </style>

    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css" />
    <script src="https://js.geoscene.cn/4.32/"></script>

    <script>
      require([
        "geoscene/WebMap",
        "geoscene/layers/FeatureLayer",
        "geoscene/views/MapView",
        "geoscene/widgets/Legend"
      ], (WebMap, FeatureLayer, MapView, Legend) => {

        const url = "https://services1.arcgis.com/4yjifSiIG17X0gW4/arcgis/rest/services/FatalAccidents2017/FeatureServer";

        const layer = new FeatureLayer({
          title: "Fatal car accidents (2017)",
          url
        });

        const colors = ["rgba(115, 0, 115, 0)", "#820082", "#910091", "#a000a0", "#af00af", "#c300c3", "#d700d7", "#eb00eb", "#ff00ff", "#ff58a0", "#ff896b", "#ffb935", "#ffea00"];

        layer.renderer = {
          type: "heatmap",
          colorStops: [
            { color: colors[0], ratio: 0 },
            { color: colors[1], ratio: 0.083 },
            { color: colors[2], ratio: 0.166 },
            { color: colors[3], ratio: 0.249 },
            { color: colors[4], ratio: 0.332 },
            { color: colors[5], ratio: 0.415 },
            { color: colors[6], ratio: 0.498 },
            { color: colors[7], ratio: 0.581 },
            { color: colors[8], ratio: 0.664 },
            { color: colors[9], ratio: 0.747 },
            { color: colors[10], ratio: 0.83 },
            { color: colors[11], ratio: 0.913 },
            { color: colors[12], ratio: 1 }
          ],
          radius: 18,
          maxDensity: 0.04625,
          minDensity: 0
        };

        const map = new WebMap({
          basemap: {
            portalItem: {
              id: "90b5f4f58bb94d01b33028cc4dba3d74"
            }
          },
          layers: [ layer ]
        });

        const view = new MapView({
          container: "viewDiv",
          center: [-117.79621, 33.91474],
          scale: 1155581,
          constraints: {
            snapToZoom: false,
            minScale: 4622324,
            maxScale: 1155500
          },
          map
        });

        view.ui.add(
          new Legend({
            view
          }),
        "top-right");

      });
    </script>
  </head>

  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```


## 片段 1

```html
<html>
  <head>

    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>

    <title>
      Fatal car crashes
    </title>

    <style>
      html,
      body,
      #viewDiv {
        padding: 0;
        margin: 0;
        height: 100%;
        width: 100%;
      }
    </style>

    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css" />
    <script src="https://js.geoscene.cn/4.32/"></script>

    <script>
      require([
        "geoscene/WebMap",
        "geoscene/layers/FeatureLayer",
        "geoscene/views/MapView",
        "geoscene/widgets/Legend"
      ], (WebMap, FeatureLayer, MapView, Legend) => {

        const url = "https://services1.arcgis.com/4yjifSiIG17X0gW4/arcgis/rest/services/FatalAccidents2017/FeatureServer";

        const layer = new FeatureLayer({
          title: "Fatal car accidents (2017)",
          url
        });

        const colors = ["rgba(115, 0, 115, 0)", "#820082", "#910091", "#a000a0", "#af00af", "#c300c3", "#d700d7", "#eb00eb", "#ff00ff", "#ff58a0", "#ff896b", "#ffb935", "#ffea00"];

        layer.renderer = {
          type: "heatmap",
          colorStops: [
            { color: colors[0], ratio: 0 },
            { color: colors[1], ratio: 0.083 },
            { color: colors[2], ratio: 0.166 },
            { color: colors[3], ratio: 0.249 },
            { color: colors[4], ratio: 0.332 },
            { color: colors[5], ratio: 0.415 },
            { color: colors[6], ratio: 0.498 },
            { color: colors[7], ratio: 0.581 },
            { color: colors[8], ratio: 0.664 },
            { color: colors[9], ratio: 0.747 },
            { color: colors[10], ratio: 0.83 },
            { color: colors[11], ratio: 0.913 },
            { color: colors[12], ratio: 1 }
          ],
          radius: 18,
          maxDensity: 0.04625,
          minDensity: 0
        };

        const map = new WebMap({
          basemap: {
            portalItem: {
              id: "90b5f4f58bb94d01b33028cc4dba3d74"
            }
          },
          layers: [ layer ]
        });

        const view = new MapView({
          container: "viewDiv",
          center: [-117.79621, 33.91474],
          scale: 1155581,
          constraints: {
            snapToZoom: false,
            minScale: 4622324,
            maxScale: 1155500
          },
          map
        });

        view.ui.add(
          new Legend({
            view
          }),
        "top-right");

      });
    </script>
  </head>

  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```


## 片段 2

```javascript
const colors = ["rgba(115, 0, 115, 0)", "#820082", "#910091", "#a000a0", "#af00af", "#c300c3", "#d700d7", "#eb00eb", "#ff00ff", "#ff58a0", "#ff896b", "#ffb935", "#ffea00"];
    layer.renderer = {
        type: "heatmap",
        field: "Number_of_Drinking_Drivers",
        colorStops: [
            { color: colors[0], ratio: 0 },
            { color: colors[1], ratio: 0.083 },
            { color: colors[2], ratio: 0.166 },
            { color: colors[3], ratio: 0.249 },
            { color: colors[4], ratio: 0.332 },
            { color: colors[5], ratio: 0.415 },
            { color: colors[6], ratio: 0.498 },
            { color: colors[7], ratio: 0.581 },
            { color: colors[8], ratio: 0.664 },
            { color: colors[9], ratio: 0.747 },
            { color: colors[10], ratio: 0.83 },
            { color: colors[11], ratio: 0.913 },
            { color: colors[12], ratio: 1 }
        ],
        radius: 18,
        maxDensity: 0.00875,
        minDensity: 0
    };
```


## 片段 3

```javascript
const view = new MapView({
        container: "viewDiv",
        map: map,
        constraints: {
            minScale: 1155582,
            snapToZoom: false
        }
    });
```


## 片段 4

```javascript
reactiveUtils.watch(
        () => view.scale,
        () => {
            layer.renderer = view.scale <= 72224 ? simpleRenderer : heatmapRenderer;
        }
    );
```


## 片段 5

```javascript
maxDensity: 0.319,
        minDensity: 0,
        // settings for heatmap apply only to this scale
        // so renderer will look consistent without
        // dynamically updating on zoom

        referenceScale: 36111,

        radius: 6,
        legendOptions: {
            minLabel: "Low tree density",
            maxLabel: "High tree density"
        }
    };
```


## 片段 6

```javascript
const { renderer } = await heatmapRendererCreator.createRenderer({ layer, view });
    renderer.referenceScale = view.scale;
    layer.renderer = renderer;
```

