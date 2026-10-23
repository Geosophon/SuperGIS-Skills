# 全球场景和局部场景

接到当前项目时，用项目里的地图容器替换示例中的容器，资源地址换成项目能访问的地址，密钥继续用占位符。离开页面时按该库的销毁方式移除地图、图层和监听。下面是这条官方案例的完整写法。GeoScene 与 ArcGIS 分开写，不要互相替换。

出处：`https://doc.geoscene.cn/javascript/4.32/visualization/3d-visualization/globes-and-local-scenes/`

## 页面

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <meta name="viewport" content="initial-scale=1, maximum-scale=1, user-scalable=no" />
    <title>GeoScene</title>
    <style>
        html, body, #viewDiv { padding: 0; margin: 0; height: 100%; width: 100%; }
    </style>
    <link rel="stylesheet" href="https://js.geoscene.cn/4.32/geoscene/themes/light/main.css">
    <script src="https://js.geoscene.cn/4.32/"></script>
</head>
<body>
    <div id="viewDiv"></div>
    <script>
require(["geoscene/Map", "geoscene/views/MapView"], function(Map, MapView) {
const map = new Map({
        basemap: "tianditu-vector",
        layers: [
            uakesDepthLayer
        ],
        ground: {
            navigationConstraint: {
                type: "none"
            },
            opacity: 0.8
        }
    });

    const view = new SceneView({
        container: "viewDiv",
        map: map,
        // Indicates to create a local scene
        viewingMode: "local",
        // Use the exent defined in clippingArea to define the bounds of the scene
        clippingArea: {
            xmax: -10834217,
            xmin: -10932882,
            ymax: 4493918,
            ymin: 4432667,
            spatialReference: {
                wkid: 3857
            }
        },
        camera: {
            position: [
              -98.36408160,
              36.42115060,
              26124.42603
            ],
            heading: 32.37,
            tilt: 78.08
        },

        // Turns off atmosphere and stars settings
        environment: {
            atmosphere: null,
            starsEnabled: false
        }
    });
});
    </script>
</body>
</html>
```


## 片段 1

```javascript
// In the GeoScene JS API, the Map class is used
 // to define both maps and scenes.
 const map = new Map({
    basemap: "tianditu-vector",
    ground: "world-elevation"
 });
```


## 片段 2

```javascript
const sceneView = new SceneView({
        map: map,
        camera: {
            position: [
                -41.18215285,
                -86.13467977,
                9321113.29449
            ],
            heading: 359.73,
            tilt: 68.57
        },
        viewingMode: "local",
        container: "view2Div"
    });
```


## 片段 3

```javascript
const map = new Map({
    basemap: new Basemap({
    baseLayers: [
        new TileLayer({
            url: "https://tiles.arcgis.com/tiles/nGt4QxSblgDfeJn9/arcgis/rest/services/VintageShadedRelief/MapServer"
        })
    ]}),
    layers: [csvLayer]
 });

const view = new SceneView({
    container: "viewDiv",
    map: map,
    // Indicates to create a global scene
    viewingMode: "global",
    camera: {
        position: [
            -63.77153412,
            20.75790715,
            25512548.00000
        ],
        heading: 0.00,
        tilt: 0.10
    },
    constraints: {
        altitude: {
            min: 700000
        }
    },
    alphaCompositingEnabled: true,
    highlightOptions: {
        fillOpacity: 0,
        color: "#ffffff"
    },
    environment: {
        background: {
            type: "color",
            color: [0, 0, 0, 0]
        },
        atmosphere: null,
        starsEnabled: false
    }
});
```


## 片段 4

```javascript
const map = new Map({
        basemap: "tianditu-vector",
        layers: [
            uakesDepthLayer
        ],
        ground: {
            navigationConstraint: {
                type: "none"
            },
            opacity: 0.8
        }
    });

    const view = new SceneView({
        container: "viewDiv",
        map: map,
        // Indicates to create a local scene
        viewingMode: "local",
        // Use the exent defined in clippingArea to define the bounds of the scene
        clippingArea: {
            xmax: -10834217,
            xmin: -10932882,
            ymax: 4493918,
            ymin: 4432667,
            spatialReference: {
                wkid: 3857
            }
        },
        camera: {
            position: [
              -98.36408160,
              36.42115060,
              26124.42603
            ],
            heading: 32.37,
            tilt: 78.08
        },

        // Turns off atmosphere and stars settings
        environment: {
            atmosphere: null,
            starsEnabled: false
        }
    });
```

