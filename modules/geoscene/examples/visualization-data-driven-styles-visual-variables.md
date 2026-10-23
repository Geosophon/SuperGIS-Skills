# 视觉变量

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/data-driven-styles/visual-variables/`

## 页面

```html
<html>
    <head>

        <meta charset="utf-8" />
        <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
        <title>GeoScene Developer Guide: Visual variables (color)</title>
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
            "geoscene/Map",
            "geoscene/views/MapView",
            "geoscene/layers/FeatureLayer",
            "geoscene/widgets/Legend",
            "geoscene/widgets/Expand"
        ], function(
            Map,
            MapView,
            FeatureLayer,
            Legend,
            Expand
        ) {
            const referenceScale = 9244650*4;

            const renderer = {
            type: "simple",
            symbol: {
                type: "simple-marker",
                style: "circle",
                color: [250, 250, 250],
                outline: {
                color: [255, 255, 255, 0.5],
                width: 0.5
                },
                size: "8px"
            },
            visualVariables: [
                {
                type: "color",
                field: "TEMP",
                stops: [
                    { value: 20, color: "#2b83ba" },
                    { value: 35, color: "#abdda4" },
                    { value: 50, color: "#ffffbf" },
                    { value: 65, color: "#fdae61" },
                    { value: 80, color: "#d7191c" }
                ]
                }
            ]
            };
            const layer = new FeatureLayer({
            url: "https://services9.arcgis.com/RHVPKKiFTONKtxq3/arcgis/rest/services/NOAA_METAR_current_wind_speed_direction_v1/FeatureServer",
            title: "Current weather conditions",
            renderer: renderer
            });

            const map = new Map({
            basemap: "tianditu-vector",
            layers: [layer]
            });

            const view = new MapView({
            container: "viewDiv",
            map: map,
            scale: referenceScale,
            center: [108.9, 34.5],
            constraints: {
                snapToZoom: false
            }
            });

            view.ui.add(new Expand({
            content: new Legend({
                view: view
            }),
            view: view,
            expanded: false
            }), "top-right");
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
        <title>GeoScene Developer Guide: Visual variables (color)</title>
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
            "geoscene/Map",
            "geoscene/views/MapView",
            "geoscene/layers/FeatureLayer",
            "geoscene/widgets/Legend",
            "geoscene/widgets/Expand"
        ], function(
            Map,
            MapView,
            FeatureLayer,
            Legend,
            Expand
        ) {
            const referenceScale = 9244650*4;

            const renderer = {
            type: "simple",
            symbol: {
                type: "simple-marker",
                style: "circle",
                color: [250, 250, 250],
                outline: {
                color: [255, 255, 255, 0.5],
                width: 0.5
                },
                size: "8px"
            },
            visualVariables: [
                {
                type: "color",
                field: "TEMP",
                stops: [
                    { value: 20, color: "#2b83ba" },
                    { value: 35, color: "#abdda4" },
                    { value: 50, color: "#ffffbf" },
                    { value: 65, color: "#fdae61" },
                    { value: 80, color: "#d7191c" }
                ]
                }
            ]
            };
            const layer = new FeatureLayer({
            url: "https://services9.arcgis.com/RHVPKKiFTONKtxq3/arcgis/rest/services/NOAA_METAR_current_wind_speed_direction_v1/FeatureServer",
            title: "Current weather conditions",
            renderer: renderer
            });

            const map = new Map({
            basemap: "tianditu-vector",
            layers: [layer]
            });

            const view = new MapView({
            container: "viewDiv",
            map: map,
            scale: referenceScale,
            center: [108.9, 34.5],
            constraints: {
                snapToZoom: false
            }
            });

            view.ui.add(new Expand({
            content: new Legend({
                view: view
            }),
            view: view,
            expanded: false
            }), "top-right");
        });
        </script>
    </head>
    <body>
        <div id="viewDiv"></div>
    </body>
</html>
```


## 片段 2

```html
<!DOCTYPE html>
<html>
    <head>

        <meta charset="utf-8" />
        <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
        <title>Size visual variable</title>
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
            "geoscene/Map",
            "geoscene/views/MapView",
            "geoscene/layers/FeatureLayer",
            "geoscene/widgets/Legend",
            "geoscene/widgets/Expand"
        ], function(
            Map,
            MapView,
            FeatureLayer,
            Legend,
            Expand
        ) {
            const referenceScale = 9244650*2;
            const renderer = {
                type: "simple",
                symbol: {
                    type: "simple-marker",
                    style: "circle",
                    color: [50, 50, 50, 0.4],
                    outline: {
                    color: [255, 255, 255, 0.3],
                    width: 0.2
                },
                size: "8px"
            },
            visualVariables: [{
                type: "size",
                field: "WIND_SPEED",
                minDataValue: 5,
                maxDataValue: 60,
                minSize: 4,
                maxSize: 22
            }]};
            const layer = new FeatureLayer({
                url:"https://services9.arcgis.com/RHVPKKiFTONKtxq3/arcgis/rest/services/NOAA_METAR_current_wind_speed_direction_v1/FeatureServer",
                title: "Current weather conditions",
                renderer: renderer
            });

            const map = new Map({
                basemap: "tianditu-vector",
                layers: [layer]
            });

            const view = new MapView({
                container: "viewDiv",
                map: map,
                scale: referenceScale,
                center: [108.9, 34.5],
                constraints: {
                    snapToZoom:false
                }
            });

            view.ui.add(new Expand({
                content: new Legend({
                    view: view
                }),
                view: view,
                expanded: false
            }), "top-right");
        });
        </script>
    </head>
    <body>
        <div id="viewDiv"></div>
    </body>
</html>
```


## 片段 3

```html
<!doctype html>
<html>
  <head>

    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no"/>
    <title>Rotation visual variable</title>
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
        "geoscene/Map",
        "geoscene/views/MapView",
        "geoscene/layers/FeatureLayer",
        "geoscene/widgets/Legend",
        "geoscene/widgets/Expand",
      ], function (Map, MapView, FeatureLayer, Legend, Expand) {
        const referenceScale = 9244650 * 2;
        const renderer = {
          type: "simple",
          symbol: {
            type: "simple-marker",
            // Arrow marker defined as SVG path
            path: "M14.5,29 23.5,0 14.5,9 5.5,0z",
            color: [50, 50, 50],
            outline: {
              color: [255, 255, 255, 0.5],
              width: 0.5,
            },
            angle: 180,
            size: "20px",
          },
          visualVariables: [
            {
              type: "rotation",
              field: "WIND_DIRECT",
              rotationType: "geographic",
            },
          ],
        };

        // Set the renderer on the feature layer
        const layer = new FeatureLayer({
          url: "https://services9.arcgis.com/RHVPKKiFTONKtxq3/arcgis/rest/services/NOAA_METAR_current_wind_speed_direction_v1/FeatureServer",
          title: "Current weather conditions",
          renderer: renderer,
        });

        const map = new Map({
          basemap: "tianditu-vector",
          layers: [layer],
        });

        const view = new MapView({
          container: "viewDiv",
          map: map,
          scale: referenceScale,
          center: [108.9, 34.5],
          constraints: {
            snapToZoom: false,
          },
        });

        view.ui.add(
          new Expand({
            content: new Legend({
              view: view,
            }),
            view: view,
            expanded: false,
          }),
          "top-right"
        );
      });
    </script>
  </head>
  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```


## 片段 4

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no" />
    <title>GeoScene Developer Guide: Visual variables (opacity)</title>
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

    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/dark/main.css" />
    <script src="https://js.geoscene.cn/4.32/"></script>

    <script>
      require([
        "geoscene/Map",
        "geoscene/views/MapView",
        "geoscene/layers/FeatureLayer",
        "geoscene/widgets/Legend",
        "geoscene/widgets/Expand"
      ], function(
        Map,
        MapView,
        FeatureLayer,
        Legend,
        Expand
      ) {
        const referenceScale = 9244650*2;

        function createSymbol(color){
          return {
            type: "simple-fill",
            outline: {
              color: "rgba(50,50,50,0.1)",
              width: 0.5
            },
            color,
            style: "solid"
          }
        }

        const renderer = {
          type: "unique-value",
          field: "DOM_CROP_ACRES",
          uniqueValueInfos: [{
            value: "Corn",
            symbol: createSymbol("#e6d800")
          }, {
            value: "Wheat",
            symbol: createSymbol("#9b19f5")
          }, {
            value: "Soybeans",
            symbol: createSymbol("#0bb4ff")
          }, {
            value: "Cotton",
            symbol: createSymbol("#50e991")
          }, {
            value: "Vegetables",
            symbol: createSymbol("#e60049")
          }],
          visualVariables: [
            {
              type: "opacity",
              field: "TotalFarmedAcres",
              normalizationField: "AREA_ACRES",
              legendOptions: {
                showLegend: false,
              },
              stops: [
                { value: 0.0, opacity: 0.2 },
                { value: 0.1, opacity: 0.5 },
                { value: 0.5, opacity: 0.8 },
                { value: 0.9, opacity: 1.0 }
              ]
            }
          ]
        };

        // Set the renderer on the feature layer
        const layer = new FeatureLayer({
          url: "https://services.arcgis.com/V6ZHFr6zdgNZuVG0/arcgis/rest/services/US_county_crops_2007_clean/FeatureServer/0",
          title: "U.S. counties",
          renderer: renderer
        });

        const map = new Map({
          basemap: "tianditu-vector",
          layers: [layer]
        });

        const view = new MapView({
          container: "viewDiv",
          map: map,
          scale: referenceScale,
          center: [ -95, 38.5 ],
          constraints: {
            snapToZoom:false
          }
        });

        view.ui.add(new Expand({
          content: new Legend({
            view: view
          }),
          view: view,
          expanded: false
        }), "top-right");
      });
    </script>
  </head>
  <body>
    <div id="viewDiv"></div>
  </body>
</html>
```

